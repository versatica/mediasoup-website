## DataConsumer
{: #DataConsumer}

<section markdown="1">

A data copnsumer represents an endpoint capable of receiving data messages from a mediasoup `Router`. A data consumer can use [SCTP](https://tools.ietf.org/html/rfc4960) (AKA DataChannel) to receive those messages, or can directly receive them in the Node.js application if the data consumer was created on top of a `DirectTransport`.

</section>


### Dictionaries
{: #DataConsumer-dictionaries}

<section markdown="1">

#### DataConsumerOptions
{: #DataConsumerOptions .code}

<div markdown="1" class="table-wrapper L3">

Field            | Type    | Description   | Required | Default
---------------- | ------- | ------------- | -------- | ---------
`dataProducerId` | String  | The id of the data producer to consume. | Yes |
`ordered`        | Boolean | Just if consuming over SCTP. Whether data messages must be received in order. If `true` the messages will be sent reliably. | No | The value in the data producer (if it's of type 'sctp') or `true` (if it's of type 'direct').
`maxPacketLifeTime` | Number | Just if consuming over SCTP. When `ordered` is `false`, it indicates the time (in milliseconds) after which a SCTP packet will stop being retransmitted. | No | The value in the data producer (if it's of type 'sctp') or unset (if it's of type 'direct').
`maxRetransmits` | Number | Just if consuming over SCTP. When `ordered` is `false`, it indicates the maximum number of times a packet will be retransmitted. | No | The value in the data producer (if it's of type 'sctp') or unset (if it's of type 'direct').
`paused`         | Boolean | Whether the data consumer must start in paused mode. | No | `false`
`subchannels`    | Array&lt;Number&gt; | Subchannels (unsigned 16 bit integers) this data consumer initially subscribes to. | No |
`appData`        | [AppData](#AppData) | Custom application data. | No | `{ }`

</div>

</section>


### Enums
{: #DataConsumer-enums}

<section markdown="1">

#### DataConsumerType
{: #DataConsumerType .code}

<div markdown="1" class="table-wrapper L2">

Value    | Description
-------- | -------------
"sctp"   | The endpoint receives messages using the SCTP protocol.
"direct" | Messages are received directly by the Node.js process over a direct transport.

</div>

</section>


### Properties
{: #DataConsumer-properties}

<section markdown="1">

#### dataConsumer.id
{: #dataConsumer-id .code}

Data consumer identifier.

> `@type` String, read only

#### dataConsumer.dataProducerId
{: #dataConsumer-dataProducerId .code}

The associated data producer identifier.

> `@type` String, read only

#### dataConsumer.closed
{: #dataConsumer-closed .code}

Whether the data consumer is closed.

> `@type` Boolean, read only

#### dataConsumer.type
{: #dataConsumer-type .code}

The type of the data consumer.

> `@type` [DataConsumerType](#DataConsumerType), read only

#### dataConsumer.sctpStreamParameters
{: #dataConsumer-sctpStreamParameters .code}

The SCTP stream parameters (just if the data consumer `type` is 'sctp').

> `@type` [SctpStreamParameters](/documentation/v3/mediasoup/sctp-parameters/#SctpStreamParameters)\|Undefined, read only

#### dataConsumer.label
{: #dataConsumer-label .code}

The data consumer label.

> `@type` String , read only

#### dataConsumer.protocol
{: #dataConsumer-protocol .code}

The data consumer sub-protocol.

> `@type` String , read only

#### dataConsumer.paused
{: #dataConsumer-paused .code}

Whether the data consumer is paused.

> `@type` Boolean, read only

#### dataConsumer.dataProducerPaused
{: #dataConsumer-dataProducerPaused .code}

Whether the associated data producer is paused.

> `@type` Boolean, read only

#### dataConsumer.subchannels
{: #dataConsumer-subchannels .code}

Subchannels (unsigned 16 bit integers) this data consumer is currently subscribed to.

> `@type` Array&lt;Number&gt;, read only

#### dataConsumer.appData
{: #dataConsumer-appData .code}

Custom data provided by the application in [transport.consumeData()](#transport-consumedata). The app can modify it at any time.

> `@type` [AppData](#AppData)

#### dataConsumer.observer
{: #dataConsumer-observer .code}

See the [Observer Events](#DataConsumer-observer-events) section below.

> `@type` [EventEmitter](https://nodejs.org/api/events.html#events_class_eventemitter), read only

</section>


### Methods
{: #DataConsumer-methods}

<section markdown="1">

#### dataConsumer.close()
{: #dataConsumer-close .code}

Closes the data consumer.

#### dataConsumer.getStats()
{: #dataConsumer-getStats .code}

Returns current statistics of the data consumer.

> `@async`
> 
> `@returns` Array&lt;[DataConsumerStats](/documentation/v3/mediasoup/rtc-statistics/#DataConsumerStats)&gt;

<div markdown="1" class="note">
Check the [DataConsumer Statistics](/documentation/v3/mediasoup/rtc-statistics/#DataConsumer-Statistics) section for more details.
</div>

#### dataConsumer.getBufferedAmount()
{: #dataConsumer-getBufferedAmount .code}

Only for non direct transports. Returns the number of bytes of data currently buffered to be sent over the underlaying SCTP stream.

> `@async`
> 
> `@returns` Number;

#### dataConsumer.setBufferedAmountLowThreshold(threshold)
{: #dataConsumer-setBufferedAmountLowThreshold .code}

Only for non direct transports. Whenever the underlaying SCTP stream buffered bytes drop to this value, [bufferedamountlow](#dataConsumer-on-bufferedamountlow) event is fired.

<div markdown="1" class="table-wrapper L3">

Argument     | Type    | Description | Required | Default 
------------ | ------- | ----------- | -------- | ----------
`threshold`  | Number  | Bytes of buffered outgoing data that is considered low for this SCTP stream. It must be lower than the `sctpPerStreamSendQueueLimit` of the transport, otherwise the method rejects with `TypeError`. | Yes |

</div>

<div markdown="1" class="note">
Until this method is called, the threshold is the `sctpDefaultStreamBufferedAmountLowThreshold` given when creating the transport (1024 by default).
</div>

> `@async`

#### dataConsumer.send(message, ppid)
{: #dataConsumer-send .code}

Sends messages from the Node.js process to the remote endpoint. It returns the current buffered amount (in bytes) after sending/queuing the message.

<div markdown="1" class="note">
- Just available in data consumers of type "SCTP".
- If the data cannot be sent due to the underlying SCTP send buffer being full, the method will fail with an Error instance which `message` equals `sctpsendbufferfull`.
</div>

<div markdown="1" class="table-wrapper L3">

Argument  | Type    | Description | Required | Default 
--------- | ------- | ----------- | -------- | ----------
`message` | String\|Buffer | Message to be sent (can be binary by using a Node.js Buffer). | Yes |
`ppid`    | Number | Mimics the [SCTP Payload Protocol Identifier](https://www.iana.org/assignments/sctp-parameters/sctp-parameters.xhtml#sctp-parameters-25). In most cases it must not be set. | No | 51 (`WebRTC String`) if `message` is a String, 53 (`WebRTC Binary`) if it's a Buffer, and 56 (`WebRTC String Empty`) or 57 (`WebRTC Binary Empty`) if it's empty, in which case a 1 byte payload (a space or a zero byte) is sent instead.

</div>

```javascript
const stringMessage = "hello";
const binaryMessage = Buffer.from([ 1, 2, 3, 4 ]);

await dataConsumer.send(stringMessage);
const bufferedAmount = await dataConsumer.send(binaryMessage);
```

> `@async`
>
> `@returns` Number;

#### dataConsumer.pause()
{: #dataConsumer-pause .code}

Pauses the data consumer (no messages are sent to the consuming endpoint).

> `@async`

#### dataConsumer.resume()
{: #dataConsumer-resume .code}

Resumes the data consumer (messages are sent again to the consuming endpoint).

> `@async`

#### dataConsumer.setSubchannels(subchannels)
{: #dataConsumer-setSubchannels .code}

Update subchannels this data consumer is subscribed to.

<div markdown="1" class="table-wrapper L3">

Argument  | Type    | Description | Required | Default 
--------- | ------- | ----------- | -------- | ----------
`subchannels` | Array&lt;Number&gt; | Subchannels (unsigned 16 bit integers) this data consumer is subscribed to. | Yes |

</div>

> `@async`

```javascript
dataConsumer.setSubchannels([ 1, 4 ]);
```

#### dataConsumer.addSubchannel(subchannel)
{: #dataConsumer-addSubchannel .code}

Add a subchannel to the list of subchannels this data consumer is subscribed to.

<div markdown="1" class="table-wrapper L3">

Argument  | Type    | Description | Required | Default 
--------- | ------- | ----------- | -------- | ----------
`subchannel` | Number | Subchannel (unsigned 16 bit integer). | Yes |

</div>

> `@async`

#### dataConsumer.removeSubchannel(subchannel)
{: #dataConsumer-removeSubchannel .code}

Remove a subchannel from the list of subchannels this data consumer is subscribed to.

<div markdown="1" class="table-wrapper L3">

Argument  | Type    | Description | Required | Default 
--------- | ------- | ----------- | -------- | ----------
`subchannel` | Number | Subchannel (unsigned 16 bit integer). | Yes |

</div>

> `@async`

</section>


### Events
{: #DataConsumer-events}

<section markdown="1">

#### dataConsumer.on("transportclose", fn())
{: #dataConsumer-on-transportclose .code}

Emitted when the transport this data consumer belongs to is closed for whatever reason. The data consumer itself is also closed.

```javascript
dataConsumer.on("transportclose", () =>
{
  console.log("transport closed so dataConsumer closed");
});
```

#### dataConsumer.on("dataproducerclose", fn())
{: #dataConsumer-on-dataproducerclose .code}

Emitted when the associated data producer is closed for whatever reason. The data consumer itself is also closed.

```javascript
dataConsumer.on("dataproducerclose", () =>
{
  console.log("associated data producer closed so dataConsumer closed");
});
```

#### dataConsumer.on("dataproducerpause", fn())
{: #dataConsumer-on-dataproducerpause .code}

Emitted when the associated data producer is paused.

#### dataConsumer.on("dataproducerresume", fn())
{: #dataConsumer-on-dataproducerresume .code}

Emitted when the associated data producer is resumed.

#### dataConsumer.on("message", fn(message, ppid))
{: #dataConsumer-on-message .code}

Emitted when a message has been received from the corresponding data producer,

<div markdown="1" class="note">
Just available in direct transports, this is, those created via `router.createDirectTransport()`.
</div>

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description   
----------- | ------- | ----------------
`message`   | Buffer  | Received message. It's always a Node.js Buffer.
`ppid`      | Number  | Mimics the [SCTP Payload Protocol Identifier](https://www.iana.org/assignments/sctp-parameters/sctp-parameters.xhtml#sctp-parameters-25). Typically it's 51 (`WebRTC String`) if `message` is a String, 53 (`WebRTC Binary`) if it's a Buffer, and 56 (`WebRTC String Empty`) or 57 (`WebRTC Binary Empty`) if it was sent empty, in which case `message` is a 1 byte filler (a space or a zero byte) to be ignored.

</div>

```javascript
dataConsumer.on("message", (message, ppid) =>
{
  if (ppid === 51)
    console.log("text message received:", message.toString("utf-8"));
  else if (ppid === 53)
    console.log("binary message received");
});
```

#### dataConsumer.on("sctpsendbufferfull")
{: #dataConsumer-on-sctpsendbufferfull .code}

Emitted when a message could not be sent because the SCTP send buffer was full.

#### dataConsumer.on("bufferedamountlow", fn(bufferedAmount))
{: #dataConsumer-on-bufferedamountlow .code}

Emitted when the underlaying SCTP stream buffered bytes drop down to the [buffered amount low threshold](#dataConsumer-setBufferedAmountLowThreshold).

It's also emitted after [sctpsendbufferfull](#dataConsumer-on-sctpsendbufferfull) once the SCTP send buffer has room again, even if the SCTP stream buffered bytes were already at or below the [buffered amount low threshold](#dataConsumer-setBufferedAmountLowThreshold).

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description   
----------- | ------- | ----------------
`bufferedAmount`   | Number  | Number of bytes buffered in the underlaying SCTP stream.

</div>

<div markdown="1" class="note">
Only applicable for consumers of type 'sctp'.
</div>

#### dataConsumer.on("listenererror", fn(eventName, error))
{: #dataConsumer-on-listenererror .code}

Emitted when an event listener given by the application throws. The exception is silently ignored internally to not break the internal state. By listening to this event, the application can be aware of exceptions happening in its given event listeners.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description   
----------- | ------- | ----------------
`eventName` | String  | The name of the event.
`error`     | Error   | The error happening in the application given event listener.

</div>


</section>


### Observer Events
{: #DataConsumer-observer-events}

<section markdown="1">

<div markdown="1" class="note">
See the [Observer API](#observer-api) section below.
</div>

#### dataConsumer.observer.on("close", fn())
{: #dataConsumer-observer-on-close .code}

Emitted when the data consumer is closed for whatever reason.

#### dataConsumer.observer.on("pause", fn())
{: #dataConsumer-observer-on-pause .code}

Emitted when the data consumer stops sending messages, this is, when it's paused or when its associated data producer is paused, and it was not already paused by the other.

#### dataConsumer.observer.on("resume", fn())
{: #dataConsumer-observer-on-resume .code}

Emitted when the data consumer starts sending messages again, this is, when it's resumed or when its associated data producer is resumed, and the other one is not paused.

</section>
