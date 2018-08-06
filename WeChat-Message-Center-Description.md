WeChat Message Center is a web service which provides a set of APIs to accomplish   following tasks:

**1. Prepare messages to be sent and save thems in database.**

**2. Send messages by using these saved messages.**

It support a big range of message types. It can be for WeChat Official Account, WeChat work account, or Mini App. 

## 1. Prepare messages to be sent and save thems in database.

As a bussiness manager or a member of management team, you will prepare messages for different usage, such as booking success message, payment success message, check-in reminder, today's best hotel deals. You will preview and save these message into database. You will asign an unique name for each message record.

A message record can have key-value pairs and placeholders, which will be replace by the real value when sending the message.

You have APIs to create, update, and delete a record. You can find a record by id or by name.

## 2. Send messages by using these saved messages.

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

### where:

[list of key-value pairs] takes the form:

HOTEL_NAME===OYO8823&&&HOTEL_PRICE===258&&&BOOKING_ID===5566

In this way, if the message record is modified or replaced, the message you send will be modified as well.

### translation

微信消息中心是一个Web服务，它提供了一组API来完成以下任务：

**1.准备要发送的消息并将其保存在数据库中**

**2.使用这些保存消息记录发送消息**

它支持多种消息类型。 它可以用于微信官方账号，微信工作账号或小程序。

## 1.准备要发送的消息并将其保存在数据库中。

作为商务经理或管理团队成员，您将准备不同用途的消息，例如预订成功消息，付款成功消息，登记提醒，今日最佳酒店优惠。您将预览这些消息并将其保存到数据库中。您将为每条消息记录设置一个唯一的名称。

消息记录可以具有参数和占位符，在发送消息时将由实际值替换。

您有API来创建，更新和删除记录。您可以按ID或按名称查找记录。

## 2.使用这些已保存好的消息记录来发送消息。

作为应用程序开发人员，您不必担心邮件的内容和布局。您只需提供运行时值。

例如，要发送预订成功消息，您只需执行：

POST:
http://[base_url]/message/send

```json
{
   "name" : "[name of message record]",
   "toUser": "[openId]",
   "parameters": "[list of key-value pairs]"
}
```

其中[list of key-value pairs]采用以下形式：

HOTEL_NAME === OYO8823 &&& HOTEL_PRICE === 258 &&& BOOKING_ID === 5566

这样，如果修改或替换了消息记录，您发送的消息也将随之被修改