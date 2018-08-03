WeChat Message Center is a web service which provides a set of APIs to accomplish   following tasks:

## 1. Prepare messages to be sent and save thems in database.

As a bussiness manager or a member of management team, you will prepare messages for different usage, such as booking success message, payment success message, check-in reminder, today's best hotel deals. You will preview and save these message into database. You will asign a unique name for each message record.

You have APIs to create, update, and delete a record. You can find a record by id or by name.

## 2. Send messages by using these save message records.

As an application developper, you will not be worried about the content and layout of the message. You just need to provide run-time values. 

For example, for sending a booking successful message, you just need to call:

POST:
http://[base_url]/message/send

```json
{
   "name" : "[name of message record]",
   "toUser": "[openId]",
   "parameters": "[list of key-value pairs]"
}
```

where [list of key-value pairs] takes the form:

HOTEL_NAME===OYO8823&&&HOTEL_PRICE===258&&&BOOKING_ID===5566

In this way, if the message record is modified or replaced, the message you send will be modified as well.