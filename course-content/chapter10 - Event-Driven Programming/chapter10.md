# Chapter Ten: Event-Driven Programming

Every program you have written so far decides for itself what happens next: it calls a function, waits for the answer, and moves on. Even in Chapter 9, `test_lambda.py` called the handler and **waited** until it finished. Many real systems work differently. A thermometer takes a reading, a file arrives, a timer goes off — something **happens** — and a separate piece of code **reacts** to it, without the first program ever calling it. This is **event-driven programming**. In this chapter you will learn its ideas, use **Amazon SQS** to pass messages from one program to another through a **queue**, and have **Lambda** react to each message automatically. It is the last chapter of the course.

[← Back to Course Index](../table-of-contents.md)

---

## Chapter Goals

In this chapter you will **learn**:

- To explain the difference between **call-driven** and **event-driven** programs, and between **synchronous** and **asynchronous** work
- To name the roles of **producers**, **events**, and **consumers**
- To create an **SQS queue** and send, receive, and delete messages from Python
- To make a **Lambda function** run automatically for every message in a queue
- To handle bad messages and failures in a consumer

---

## Chapter Contents

- **10.1 Call-Driven and Event-Driven Programs** — Synchronous and asynchronous work, producers, events, consumers, and why a queue helps
- **10.2 Amazon SQS** — Queues and messages, sending, receiving, and deleting from Python
- **10.3 Lambda Reacting to Messages** — SQS triggers, the event, retries, and bad messages
- **10.4 Other Kinds of Events** — S3 uploads and schedules
- **10.5 Cleaning Up** — Removing what you created

---

## 10.1 Call-Driven and Event-Driven Programs

### Call-Driven

In a **call-driven** program, the caller is in charge. It calls a function, **waits**, gets the answer, and only then continues. Every program you have written works this way — including `test_lambda.py` in §9.3, which called `lambda_handler` and waited for its response:

```text
test_lambda.py ──calls──▶ lambda_handler ──returns──▶ test_lambda.py
               (waits here until lambda_handler finishes)
```

A call like this is **synchronous**: the caller and the function work in step, one after the other, and the caller cannot do anything else until the function returns. This is simple, and it is the right choice when you need the answer **right now** — for example, to show a result on the screen. But it ties the two sides together:

- If the function you call is slow, your program is slow.
- If the function is broken or being updated, your program fails.
- If a thousand readings arrive in the same second, a thousand callers wait at the same time.

### Event-Driven

In an **event-driven** design, one program reports that something **happened**, and other code **reacts** to it later:

```text
thermometer ──"new reading"──▶ queue ──▶ Lambda function
 program                       holds the    runs when the
 (done; does not wait)         message      message arrives
```

There are three roles:

| Role         | What it does                                    | Example                                          |
| ------------ | ----------------------------------------------- | ------------------------------------------------ |
| **Producer** | Notices that something happened and reports it  | A program that reads a thermometer               |
| **Event**    | A small message describing what happened        | The reading, as JSON: which city, how warm       |
| **Consumer** | Receives the event and does the work            | A Lambda function that prints or saves the reading |

The producer does **not** call the consumer. It does not even know which consumer will handle its message, or when. That is the point: each side can be changed, fixed, or scaled without the other noticing.

### Synchronous and Asynchronous

The two diagrams differ in **who waits**:

|                       | **Synchronous**                                          | **Asynchronous**                                                   |
| --------------------- | -------------------------------------------------------- | ------------------------------------------------------------------ |
| The caller            | Waits until the work is done                             | Hands the work off and carries on at once                          |
| When the work happens | Now, while the caller waits                              | Later — a moment later, or hours later if the consumer is down     |
| The caller learns the result | From the return value                             | Not directly. It has to look later (for example, in a database)   |
| Everyday example      | A phone call: you wait on the line until you get an answer | A text message: you send it and get on with your day; the answer comes when it comes |

Sending a message to a queue is **asynchronous**. `send_message` returns as soon as SQS has **stored** the message — not when the consumer has handled it. At that moment, the producer cannot know what the consumer will do with it, or whether it will succeed. That is why an asynchronous producer says "the message was **sent**", never "the message was **handled**".

Event-driven systems are usually asynchronous, and the queues in this chapter always are, but the two words mean different things. **Event-driven** is about how the parts are connected: a producer reports an event instead of calling a function. **Asynchronous** is about timing: nobody waits for the work to finish. (A button in a desktop app is event-driven but synchronous: the click is an event, and the program handles it right away while the user waits.)

> **Note:** Python also has the keywords `async` and `await`, for asynchronous code **inside one program**. That is a separate topic, not covered in this course. In this chapter, "asynchronous" always means one program handing work to another through a queue.

### An Everyday Example

Mailing a letter works this way. You write a letter and drop it in a mailbox (**producer**). The letter says what you want to tell someone (**event**). Later, a mail carrier empties the mailbox and delivers the letter (**consumer**). You do not stand at the mailbox waiting for the carrier; you walk away and get on with your day. Sending a letter is **asynchronous**. You never meet the carrier, and you do not need to know who it will be. If the carrier has a day off, the letters wait safely in the box, and nothing is lost. If there is too much mail for one carrier, the post office sends a second one, and the people mailing letters do not change anything.

The mailbox is a **queue**. On AWS, the queue service is **Amazon SQS**.

---

## 10.2 Amazon SQS

### Queues and Messages

**Amazon SQS** (Simple Queue Service) keeps **messages** in a **queue** until a consumer takes them.

| Term        | Meaning                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------- |
| **Queue**   | A named place that holds messages. It has a **URL**, which programs use to reach it.      |
| **Message** | One piece of text, up to 256 KB. Its text is called the **body**. We send JSON.           |
| **Send**    | A producer adds a message to the queue.                                                   |
| **Receive** | A consumer takes messages from the queue to work on them.                                 |
| **Delete**  | The consumer removes a message when it has finished with it.                              |

Messages stay in the queue — by default, for up to 4 days — until a consumer deletes them. If no consumer is running, they simply wait.

### Creating a Queue

1. In the AWS Console, search for **SQS** and open it (region **us-east-1**).
2. Click **Create queue**.
3. Leave the type as **Standard**.
4. **Name:** `readings-queue`
5. Leave every other setting at its default and click **Create queue**.

The queue's page shows its **URL**, which looks like this:

```text
https://sqs.us-east-1.amazonaws.com/123456789012/readings-queue
```

The number is your account id. Copy the URL. The programs in this chapter read it from a **`QUEUE_URL`** environment variable, so add `QUEUE_URL=<your queue URL>` to each run configuration (§6.1).

### Sending Messages

A message body is a **string**, so you send a dictionary as JSON (§9.1):

```python
import json
import os

import boto3

queue_url = os.environ["QUEUE_URL"]
sqs = boto3.client("sqs")

temperatures = {"Toronto": 4, "Montreal": -2, "Vancouver": 9}

for city, temperature in temperatures.items():
    reading = {"city": city, "temperature": temperature}
    response = sqs.send_message(QueueUrl=queue_url, MessageBody=json.dumps(reading))
    print(f"Sent message {response['MessageId']}")
```

```text
Sent message 564494fb-01c6-4348-88bb-0d15884b4a19
Sent message c7c93a95-79eb-4fc8-9978-7e55e5841e87
Sent message dfb74291-74ad-4090-832d-87f97af1ae3b
```

The loop builds one small dictionary per city (§8.2) and sends it as one message. SQS gives every message a unique **message id**; yours will be different. Refresh the queue's page in the console: **Messages available** now shows **3**.

### Receiving and Deleting Messages

A consumer asks the queue for messages with `receive_message`, works on each one, and then **deletes** it:

```python
import json
import os

import boto3

queue_url = os.environ["QUEUE_URL"]
sqs = boto3.client("sqs")

response = sqs.receive_message(QueueUrl=queue_url, MaxNumberOfMessages=10, WaitTimeSeconds=5)
messages = response.get("Messages", [])
print(f"Received {len(messages)} message(s)")

for message in messages:
    reading = json.loads(message["Body"])
    print(f"{reading['city']}: {reading['temperature']} degrees")
    sqs.delete_message(QueueUrl=queue_url, ReceiptHandle=message["ReceiptHandle"])
```

```text
Received 3 message(s)
Toronto: 4 degrees
Montreal: -2 degrees
Vancouver: 9 degrees
```

Run it a second time and it prints `Received 0 message(s)`: the messages were deleted.

- **`MaxNumberOfMessages`** is how many messages to take at once (at most 10).
- **`WaitTimeSeconds`** is how long to wait if the queue is empty, before returning with no messages.
- When there are no messages, the response has no `"Messages"` key, so the program uses `response.get("Messages", [])` (§6.5).
- Each message is a dictionary. **`message["Body"]`** is the text you sent, and **`message["ReceiptHandle"]`** is the ticket you need to delete it.

A **Standard** queue does not promise to return messages in the order they were sent, so they may come back in a different order for you.

### Why Delete? The Visibility Timeout

Receiving a message does **not** remove it from the queue. It only hides the message for a while — the **visibility timeout**, 30 seconds by default — so that no other consumer takes it at the same time. Then:

- If the consumer **deletes** the message within those 30 seconds, it is gone for good.
- If the consumer **crashes** before deleting it, the message becomes visible again, and the next consumer gets it.

This is how a queue makes sure that every message is handled, even when a consumer fails halfway through. Comment out the `delete_message` line, run the program, wait 30 seconds, and run it again: the same messages come back. (Then put the line back and run it once more to empty the queue.)

> **Tip:** you can also send and receive messages by hand. On the queue's page, click **Send and receive messages**. It is a quick way to see what is waiting in a queue.

---

## 10.3 Lambda Reacting to Messages

### A Trigger

Writing a program that keeps asking the queue for messages, all day long, is not much fun. Lambda can do it for you. You attach the queue to a Lambda function as a **trigger**, and from then on:

1. Lambda watches the queue.
2. When messages arrive, Lambda runs your handler and passes the messages in `event`.
3. When the handler **finishes normally**, Lambda **deletes** the messages for you.
4. When the handler **raises an exception**, Lambda does not delete them. After the visibility timeout, they become visible again and Lambda tries again.

Your handler never calls `receive_message` or `delete_message`.

![The sending program on your computer sends three readings to readings-queue. The Lambda trigger receives each message, runs your lambda_handler with it, and deletes it when the handler finishes. The handler's print output goes to CloudWatch logs. Only the handler is code you write; everything else is done by AWS.](media/sqs-trigger-overview.png)

In §10.2 you wrote both sides yourself: one program sent, another received and deleted. Now you still write the sending program, but the receiving side is split in two: **AWS** does the receiving and deleting (orange), and **you** write only what happens to each message (blue).

### A First Consumer: Look at the Event

Before writing a real consumer, look at what Lambda actually hands to your handler. The first version of the function does nothing but print its `event`.

1. Create an event function named **`print-readings`** (**Create Event Function**, newest Python 3 runtime, `LabRole`, §9.2).
2. In the browser code editor, replace the code in `lambda_function.py` with:

   ```python
   def lambda_handler(event, context):
       print(event)
   ```

3. Click **Deploy** (§9.3, "Alternative: copy and paste"). A function this short does not need a PyCharm project or a zip.

### Attaching the Queue

1. On the function's page, click **Add trigger**.
2. **Source:** **SQS**.
3. **SQS queue:** `readings-queue`.
4. Leave **Activate trigger** checked.
5. Set **Batch size** to **1**, so that each run handles one message. That keeps the logs easy to read and means that a failure affects only one message.
6. Click **Add**.

Now, **on your computer**, run the `send_message` program from §10.2 again. It sends three messages and ends. Open **Monitor → View CloudWatch logs** for `print-readings` (§9.3). Within a few seconds there are three runs, one per message, and each one printed the `event` it was given. `print` writes the whole dictionary on one line; laid out over several lines, and shortened, one of them looks like this:

```text
{'Records': [
    {'messageId': '059f36b4-87a3-44ab-83d2-661975830a7d',
     'receiptHandle': 'AQEBwJnKyrHigUMZj6rYigCgxlaS3SLy0a...',
     'body': '{"city": "Toronto", "temperature": 4}',
     'attributes': {'ApproximateReceiveCount': '1', 'SentTimestamp': '1795000000000', ...},
     'messageAttributes': {},
     'md5OfBody': '...',
     'eventSource': 'aws:sqs',
     'eventSourceARN': 'arn:aws:sqs:us-east-1:123456789012:readings-queue',
     'awsRegion': 'us-east-1'}
]}
```

Your ids and numbers will be different. Look at the queue's page as well: **0** messages available. The handler only printed, but it **finished normally**, so Lambda deleted each message.

Your program did not call the function, and the function did not call your program. The queue connects them.

### The SQS Event

This is the real event, built by Lambda from your message. It is an ordinary Python dictionary:

- `event["Records"]` is a **list**, because Lambda can pass several messages in one run. With batch size 1 it holds one record, but always **loop** over it.
- **`record["body"]`** is exactly the text your producer sent. Look at the quotes: `'{"city": "Toronto", "temperature": 4}'` is a **string** holding JSON, not a dictionary, so you still need `json.loads` to get the dictionary back.
- In the event the key is **`"body"`**, lower case. In `receive_message` (§10.2) it was `"Body"`. Both are AWS's names, and both must be spelled exactly.
- `messageId`, `receiptHandle`, and `eventSource` are written in `camelCase` because that is how **AWS** names them (§6.4). Your own variables and attributes stay `snake_case`.

The message is wrapped twice: first by the producer, which turns a dictionary into a string, and then by Lambda, which puts that string into the event. Your handler unwraps it in the opposite order:

![Three steps. 1: the producer turns the dictionary {"city": "Toronto", "temperature": 4} into a string with json.dumps. 2: Lambda copies that string, unchanged, into the body of a record, inside the Records list, inside event. 3: the handler goes from event to its Records list, loops to get each record (a dict), takes the record's body (a str), calls json.loads to get the reading (a dict), and reads its city, which is "Toronto".](media/sqs-event-unwrapping.png)

### Reading the Message

Now that you know the shape of the event, replace the code in the editor with a handler that unwraps each message:

```python
import json


def lambda_handler(event, context):
    for record in event["Records"]:
        reading = json.loads(record["body"])
        print(f"{reading['city']}: {reading['temperature']} degrees")
```

Click **Deploy**, run the `send_message` program on your computer again, and open the logs. The three new runs print:

```text
Toronto: 4 degrees
Montreal: -2 degrees
Vancouver: 9 degrees
```

The handler returns nothing. That is fine: when a queue starts the function, there is no caller waiting for an answer.

> **Tip:** for a longer consumer, develop it in PyCharm and test it on your computer first, as in §9.3. The test passes the handler a dictionary with the same shape as the event you just saw. Project 2 gives you a `test_lambda.py` that does exactly that.

### When Something Goes Wrong

Two very different things can go wrong in a consumer:

- **A bad message.** The body is not JSON, or a field is missing. Trying again will never help: the message is just as bad the second time. If the handler raises an exception, Lambda retries the message again and again, every 30 seconds, until it expires days later.
- **A temporary failure.** DynamoDB is briefly unavailable, or the lab session is restarting. Trying again a little later will probably work.

So a consumer should **catch** the exceptions that mean "bad message", log them, and move on, and let other exceptions happen so that Lambda tries again. Here is `print-readings` again, with that change:

```python
import json


def lambda_handler(event, context):
    for record in event["Records"]:
        try:
            reading = json.loads(record["body"])
            print(f"{reading['city']}: {reading['temperature']} degrees")
        except ValueError as e:
            print(f"Skipping message that is not JSON: {e}")
        except KeyError as e:
            print(f"Skipping reading with a missing field: {e}")
```

`json.loads` raises a `ValueError` (§9.1) and a missing field raises a `KeyError` (§8.1). Anything else — in a consumer that uses DynamoDB, an AWS error, for example — is not caught, so the run fails and the message comes back for another try. This is deliberately **not** `except Exception as e`: catching everything would also throw away the messages that a retry could have saved.

![Flowchart. Lambda runs your handler with one message. Did the handler finish normally? Yes: Lambda deletes the message, and it never comes back. No, an exception escaped: Lambda keeps the message in the queue and tries again after 30 seconds, the visibility timeout. Examples: a good reading is printed and deleted; a bad message such as "this is not JSON" is caught by except ValueError, so the run finishes normally and the message is deleted, never retried; a temporary failure such as DynamoDB being down is not caught, so the run fails and the message is kept and tried again. Catching an exception counts as finishing normally.](media/handler-finish-or-retry.png)

The key question is only: **did the handler finish normally?** A caught exception counts as finishing normally, so a bad message is deleted. An exception that escapes means "try again later".

Paste the new version into the editor and click **Deploy**. Then send two bad messages for real: open `readings-queue`, click **Send and receive messages**, type `this is not JSON` as the body, and click **Send message**. Then send a second message with the body `{"city": "Montreal"}`. The `print-readings` log shows:

```text
Skipping message that is not JSON: Expecting value: line 1 column 1 (char 0)
Skipping reading with a missing field: 'temperature'
```

In both runs the handler caught the exception, so the run **finished normally**, Lambda deleted the message, and it will not come back.

> **Beyond this course:** real systems also give the queue a **dead-letter queue**, a second queue where SQS moves a message after it has failed a set number of times, so a person can look at it. And because SQS may, rarely, deliver the same message **twice**, careful consumers make sure that handling a message twice does no harm.

### See the Queue at Work

The real test of an event-driven system is what happens when the consumer is **not** running.

1. On the `print-readings` page, open **Configuration → Triggers**, select the SQS trigger, choose **Edit**, clear **Activate trigger**, and save. Lambda stops taking messages from the queue.
2. Run the `send_message` program from §10.2. It works exactly as before — because sending is asynchronous, the producer does not know or care that nobody is reading its messages.
3. Open `readings-queue` in the SQS console: **Messages available** shows **3**. The messages are waiting, safe in the queue, and the `print-readings` log shows nothing new.
4. Turn the trigger back on. Within seconds, Lambda runs for all three messages, the log shows the three readings, and the queue is empty again.

![Two panels. Trigger off: the sending program sends three readings, they wait in readings-queue (Available: 3), and print-readings does not run. Nothing is lost, and the sending program does not notice. Trigger on: print-readings runs once per message, the logs show Toronto: 4, Montreal: -2, and Vancouver: 9, and the queue is empty (Available: 0).](media/trigger-off-on.png)

This is the mailbox from §10.1: when the carrier has a day off, people keep mailing letters, and the letters wait in the box until the carrier comes back.

### ⚠️ Common Errors with SQS Triggers

| What you see                                                                     | Cause and fix                                                                                                              |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Messages are sent, but nothing appears in the function's logs                    | The trigger is missing or not active. Check **Configuration → Triggers**. Also check that the producer's `QUEUE_URL` is the URL of the queue the trigger uses. |
| The queue keeps showing the same message, and the logs show the same error every 30 seconds | The handler raises an exception for that message, so Lambda keeps retrying it. Read the error in the logs and fix the code; for a bad message, catch the exception. |
| The logs still show the output of your old code                                 | You edited the code in the browser but did not click **Deploy**. Nothing changes until you do.                           |
| `"errorType": "KeyError"` with the name of an environment variable               | The variable is set in your run configuration but not in the function. The error happens when the function loads, before the handler runs. |
| Adding the trigger fails with `... does not have permissions to call ReceiveMessage on SQS` | The function is not using `LabRole` (§9.2).                                                                    |
| Adding the trigger fails because the queue's visibility timeout is less than the function's timeout | You raised the function's timeout. The queue's visibility timeout must be at least as long. Edit the queue and raise it. |
| Messages are handled twice, or by the wrong function                             | Two functions have a trigger on the same queue, and each message goes to only one of them. Give each queue one consumer.    |

---

## 10.4 Other Kinds of Events

SQS is one of many **event sources** that can trigger Lambda. Two more that you may meet:

**An object uploaded to S3.** You can add an **S3** trigger to a function. Every time a file is uploaded to the bucket, Lambda runs, and `event["Records"]` describes the upload: the bucket's name in `record["s3"]["bucket"]["name"]` and the object's key in `record["s3"]["object"]["key"]`. The event does **not** contain the file itself — if the function needs the contents, it downloads them from S3 (§6.5). A program that uploads photos does not have to know that another program makes thumbnails of them.

**A schedule.** An **EventBridge** schedule triggers a function at fixed times, for example `rate(1 hour)` or every weekday at 9:00. Here the event is simply "it is time". A function scheduled every hour could look up the temperature and send a reading to `readings-queue` — a producer that nobody has to start.

The handler always looks the same: `lambda_handler(event, context)`. Only the shape of `event` changes with its source, so the first thing to do with a new kind of event is to `print(event)` and look at it in the logs.

---

## 10.5 Cleaning Up

Your AWS Academy resources stay in your account between lab sessions and use part of your lab budget while they exist. When you no longer need them:

1. **Lambda:** delete `hello`, `order-total`, and `print-readings` (**Actions → Delete**). Deleting a function also removes its triggers.
2. **SQS:** delete `readings-queue`.
3. **DynamoDB:** delete the `products` table.
4. **S3:** empty and delete any buckets left over from Chapter 6 (§6.5).

---

## Wrapping Up the Course

You started this course with `print("Hello, World!")` on your own computer. You finish it with programs that run in the cloud, store their data in a database, and talk to each other through messages instead of calls. Along the way the same few ideas kept coming back: break a problem into functions, choose the right container for the data, handle what can go wrong, and keep settings and secrets out of the code. They are the same ideas you will use in much larger programs.

---

## Key Takeaways

1. A **call-driven** program calls a function and **waits** for the answer. In an **event-driven** system, a **producer** reports that something happened, and a **consumer** reacts to the **event** later. The producer does not call the consumer
2. A call is **synchronous**: the caller waits until the work is done. Sending to a queue is **asynchronous**: `send_message` returns as soon as the message is stored, and the work happens later. An asynchronous producer can say a request was **sent**, but not what its result is
3. A **queue** sits between producers and consumers. It holds messages until they are handled, so neither side has to wait for the other, and nothing is lost while a consumer is down
4. With **`boto3.client("sqs")`**: **`send_message(QueueUrl=..., MessageBody=json.dumps(...))`** sends, **`receive_message`** takes messages (in `response.get("Messages", [])`), and **`delete_message`** with the message's **`ReceiptHandle`** removes one when it is done
5. A received message is only hidden for the **visibility timeout**. If it is not deleted in time, it comes back. That is how SQS makes sure every message gets handled
6. An **SQS trigger** runs a Lambda function for the messages in a queue. Loop over **`event["Records"]`** and use **`json.loads(record["body"])`**. When the handler finishes, Lambda deletes the messages; when it raises an exception, they are retried
7. In a consumer, **catch** the exceptions that mean a message is bad (`ValueError`, `KeyError`) and log them, but let temporary failures raise, so Lambda tries again
8. Because the queue sits in between, the producer keeps working while the consumer is stopped: the messages wait, and they are handled when the trigger is turned back on. Each queue should have **one** consumer
9. S3 uploads and **EventBridge** schedules are other event sources. The handler is the same; only the shape of `event` changes

---

*End of Chapter Ten*

[← Back to Course Index](../table-of-contents.md)
