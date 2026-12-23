## Router
{: #Router}

<section markdown="1">

A router enables injection, selection and forwarding of media streams through [Transport](#Transport) instances created on it.

<div markdown="1" class="note">
Developers may think of a mediasoup router as if it were a "multi-party conference room", although mediasoup is much more low level than that and doesn't constrain itself to specific high level use cases (for instance, a "multi-party conference room" could involve various mediasoup routers, even in different physicals hosts).
</div>

</section>


### Dictionaries
{: #Router-dictionaries}

<section markdown="1">

#### RouterOptions
{: #RouterOptions .code}

<div markdown="1" class="table-wrapper L3 M5">

Field         | Type               | Description   | Required | Default
------------- | ------------------ | ------------- | -------- | ---------
`mediaCodecs` | Array&lt;[RouterRtpCodecCapability](/documentation/v3/mediasoup/rtp-parameters-and-capabilities/#RouterRtpCodecCapability)&gt; | Router media codecs. | No | `[ ]`
`appData`      | [AppData](#AppData) | Custom application data. | No | `{ }`

</div>

<div markdown="1" class="note">
* Feature codecs such as RTX **MUST NOT** be placed into the `mediaCodecs` list.
* If `preferredPayloadType` is given in a `RouterRtpCodecCapability` (although it's unnecessary) it's extremely recommended to use a value in the 96-127 range.
</div>

#### PipeToRouterOptions
{: #PipeToRouterOptions .code}

<div markdown="1" class="table-wrapper L3 M5">

Field         | Type               | Description   | Required | Default
------------- | ------------------ | ------------- | -------- | ---------
`producerId` | String  | Producer id. | No      |
`dataProducerId` | String  | Data producer id. | No      |
`router`     | [Router](#Router) | Destination router to pipe the given producer. | Yes |
`keepId`     | Boolean | Whether the `id` of the returned producer or dataProducer should be the same than the `id` of the original producer or dataProducer. | No | `true`
`listenInfo` | [TransportListenInfo](#TransportListenInfo)| Listening information to connect both routers in the same host. | No | `{ protocol: "udp", ip: "127.0.0.1" }`
`enableSctp` | Boolean | Create a SCTP association. | No | `true`
`maxSendMessageSize` | Number | Maximum allowed size for SCTP messages sent by data consumers (in bytes). | No | 262144
`maxReceiveMessageSize` | Number | Maximum allowed size for SCTP messages received by data producers (in bytes). | No | 262144
`sctpSendBufferSize` | Number | Maximum SCTP send buffer used by data consumers (in bytes). It must be greater than 0. | No | 2000000
`sctpPerStreamSendQueueLimit` | Number | Per stream send queue size limit. Similar to `sctpSendBufferSize`, but limiting the size of individual streams. It must be greater than 0. | No | 2000000
`sctpMaxReceiverWindowBufferSize` | Number | Maximum received window buffer size (in bytes). This should be a bit larger than the largest sized message you want to be able to receive. Minimum 65536. | No | 5242880
`sctpDefaultStreamBufferedAmountLowThreshold` | Number | Default stream buffered amount low threshold (in bytes). When the buffered amount of a data consumer stream drops to or below this value, the 'bufferedamountlow' event is emitted. It must be lower than `sctpPerStreamSendQueueLimit`. | No | 1024
`sctpZeroChecksum` | [SctpZeroChecksum](#SctpZeroChecksum) | SCTP Zero Checksum alternate error detection method to announce. Set it to "none" if `listenInfo` is not a trusted network path. | No | "trusted-network"
`enableRtx` | Boolean | Enable RTX and NACK for RTP retransmission. Typically not needed since the link is typically localhost. | No | `false`
`enableSrtp` | Boolean | Enable SRTP. | No | `false`

</div>

<div markdown="1" class="note">
* Only one of `producerId` and `dataProducerId` must be provided.
* SCTP arguments will only apply the first time the underlying transports are created.
</div>

#### PipeToRouterResult
{: #PipeToRouterResult .code}

<div markdown="1" class="table-wrapper L3 M5">

Field               | Type               | Description   | Required | Default
------------------- | ------------------ | ------------- | -------- | ---------
`pipeConsumer`      | [Consumer](#Consumer) | The consumer created in the current router. | No | 
`pipeProducer`      | [Producer](#Producer) | The producer created in the target router. | No | 
`pipeDataConsumer`      | [DataConsumer](#DataConsumer) | The data consumer created in the current router. | No | 
`pipeDataProducer`      | [DataProducer](#DataProducer) | The data producer created in the target router. | No | 

</div>

</section>


### Properties
{: #Router-properties}

<section markdown="1">

#### router.id
{: #router-id .code}

Router identifier.

> `@type` String, read only

```javascript
console.log(router.id);
// => "15177e19-5665-4eba-9a6a-c6cf3db16259"
```

#### router.closed
{: #router-closed .code}

Whether the router is closed.

> `@type` Boolean, read only

#### router.rtpCapabilities
{: #router-rtpCapabilities .code}

An Object with the RTP capabilities of the router. These capabilities are typically needed by mediasoup clients to compute their sending RTP parameters.

> `@type` [RtpCapabilities](/documentation/v3/mediasoup/rtp-parameters-and-capabilities/#RtpCapabilities), read only

<div markdown="1" class="note">
* Check the [RTP Parameters and Capabilities](/documentation/v3/mediasoup/rtp-parameters-and-capabilities/) section for more details.

* See also how to [filter these RTP capabilities](/documentation/v3/tricks/#rtp-capabilities-filtering) before using them into a client.
</div>

#### router.appData
{: #router-appData .code}

Custom data provided by the application in [worker.createRouter()](#worker-createRouter). The app can modify it at any time.

>`@type` [AppData](#AppData)

#### router.observer
{: #router-observer .code}

See the [Observer Events](#Router-observer-events) section below.

> `@type` [EventEmitter](https://nodejs.org/api/events.html#events_class_eventemitter), read only

</section>


### Methods
{: #Router-methods}

<section markdown="1">

#### router.close()
{: #router-close .code}

Closes the router. Triggers a ["routerclose"](#transport-on-routerclose) event in all its transports and also ["routerclose"](#rtpObserver-on-routerclose) event in all its RTP observers.

#### router.createWebRtcTransport&lt;WebRtcTransportAppData&gt;(options)
{: #router-createWebRtcTransport .code}

Creates a new WebRTC transport.

<div markdown="1" class="table-wrapper L3">

Argument      | Type    | Description | Required | Default 
------------- | ------- | ----------- | -------- | ----------
`options` | [WebRtcTransportOptions](#WebRtcTransportOptions) | WebRTC transport options. | Yes |

</div>

<div markdown="1" class="table-wrapper L3">


TypeScript argument | Type    | Description | Required | Default 
------------------- | ------- | ----------- | -------- | ----------
`WebRtcTransportAppData` | [AppData](#AppData) | Custom `appData` definition. | No | `{ }`

</div>

> `@async`
> 
> `@returns` [WebRtcTransport](#WebRtcTransport)

```javascript
const transport = await router.createWebRtcTransport(
  {
    webRtcServer : webRtcServer
    enableUdp    : true,
    enableTcp    : false
  });
```

```javascript
const transport = await router.createWebRtcTransport(
  {
    listenInfos :
    [
      {
        protocol         : "udp", 
        ip               : "192.168.0.111", 
        announcedAddress : "88.12.10.41"
      }
    ]
  });
```

#### router.createPlainTransport&lt;PlainTransportAppData&gt;(options)
{: #router-createPlainTransport .code}

Creates a new plain transport.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description | Required | Default 
----------- | ------- | ----------- | -------- | ----------
`options`   | [PlainTransportOptions](#PlainTransportOptions) | Plain transport options. | Yes |

</div>

<div markdown="1" class="table-wrapper L3">


TypeScript argument | Type    | Description | Required | Default 
------------------- | ------- | ----------- | -------- | ----------
`PlainTransportAppData` | [AppData](#AppData) | Custom `appData` definition. | No | `{ }`

</div>

> `@async`
> 
> `@returns` [PlainTransport](#PlainTransport)

```javascript
const transport = await router.createPlainTransport(
  {
    listenInfo : { protocol: "udp", ip: "a1:22:aA::08" },
    comedia    : true
  });
```

#### router.createPipeTransport&lt;PipeTransportAppData&gt;(options)
{: #router-createPipeTransport .code}

Creates a new pipe transport.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description | Required | Default 
----------- | ------- | ----------- | -------- | ----------
`options`   | [PipeTransportOptions](#PipeTransportOptions) | Pipe transport options. | Yes |

</div>

<div markdown="1" class="table-wrapper L3">


TypeScript argument | Type    | Description | Required | Default 
------------------- | ------- | ----------- | -------- | ----------
`PipeTransportAppData` | [AppData](#AppData) | Custom `appData` definition. | No | `{ }`

</div>

> `@async`
> 
> `@returns` [PipeTransport](#PipeTransport)

```javascript
const transport = await router.createPipeTransport(
  {
    listenInfo : { protocol: "udp", ip: "192.168.1.33" },
  });
```

#### router.createDirectTransport&lt;DirectTransportAppData&gt;(options)
{: #router-createDirectTransport .code}

Creates a new direct transport.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description | Required | Default 
----------- | ------- | ----------- | -------- | ----------
`options`   | [DirectTransportOptions](#DirectTransportOptions) | Direct transport options. | No | `{ }`

</div>

<div markdown="1" class="table-wrapper L3">


TypeScript argument | Type    | Description | Required | Default 
------------------- | ------- | ----------- | -------- | ----------
`DirectTransportAppData` | [AppData](#AppData) | Custom `appData` definition. | No | `{ }`

</div>

> `@async`
> 
> `@returns` [DirectTransport](#DirectTransport)

```javascript
const transport = await router.createDirectTransport();
```

#### router.pipeToRouter(options)
{: #router-pipeToRouter .code}

Pipes the given media or data producer into another router in the same host. It creates an underlying [PipeTransport](#PipeTransport) (if not previously created) that interconnects both routers.

This is specially useful to expand broadcasting capabilities (one to many) by interconnecting different routers that run in separate workers (so in different CPU cores).

<div markdown="1" class="note warn">
- If `keepId` is set to `false` then the origin router and target router can be in the same mediasoup [Worker](#Worker) instance. However, the `id` of the returned producer or dataProducer **won't** match the `id` of the original producer or dataProducer. Instead, the `id` will be a randomly generated value.
- Otherwise, if `keepId` is `true` (default value) `router1.pipeToRouter({ router: router2, etc })` will throw if both `router1` and `router2` were created in the same mediasoup [Worker](#Worker) instance.
</div>

<div markdown="1" class="table-wrapper L3">

Argument     | Type    | Description | Required | Default 
------------ | ------- | ----------- | -------- | ----------
`options`    | [PipeToRouterOptions](#PipeToRouterOptions) | Options | Yes |

</div>

> `@async`
> 
> `@returns` [PipeToRouterResult](#PipeToRouterResult)

```javascript
// Have two workers.
const worker1 = await mediasoup.createWorker();
const worker2 = await mediasoup.createWorker();

// Create a router in each worker.
const router1 = await worker1.createRouter({ mediaCodecs });
const router2 = await worker2.createRouter({ mediaCodecs });

// Produce in router1.
const transport1 = await router1.createWebRtcTransport({ ... });
const producer1 = await transport1.produce({ ... });

// Pipe producer1 into router2.
await router1.pipeToRouter({ producerId: producer1.id, router: router2 });

// Consume producer1 from router2.
const transport2 = await router2.createWebRtcTransport({ ... });
const consumer2 = await transport2.consume({ producerId: producer1.id, ... });
```

#### router.createActiveSpeakerObserver&lt;ActiveSpeakerObserverAppData&gt;(options)
{: #router-createActiveSpeakerObserver .code}

Creates a new active speaker observer.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description | Required | Default
----------- | ------- | ----------- | -------- | ----------
`options`   | [ActiveSpeakerObserverOptions](#ActiveSpeakerObserverOptions) | Options. | No |

</div>

<div markdown="1" class="table-wrapper L3">

TypeScript argument | Type    | Description | Required | Default 
------------------- | ------- | ----------- | -------- | ----------
`ActiveSpeakerObserverAppData` | [AppData](#AppData) | Custom `appData` definition. | No | `{ }`

</div>

> `@async`
>
> `@returns` [ActiveSpeakerObserver](#ActiveSpeakerObserver)

```javascript
const activeSpeakerObserver = await router.createActiveSpeakerObserver(
  {
    interval   : 500
  });
```

#### router.createAudioLevelObserver&lt;AudioLevelObserverAppData&gt;(options)
{: #router-createAudioLevelObserver .code}

Creates a new audio level observer.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description | Required | Default 
----------- | ------- | ----------- | -------- | ----------
`options`   | [AudioLevelObserverOptions](#AudioLevelObserverOptions) | Options. | No |

</div>

<div markdown="1" class="table-wrapper L3">

TypeScript argument | Type    | Description | Required | Default 
------------------- | ------- | ----------- | -------- | ----------
`AudioLevelObserverAppData` | [AppData](#AppData) | Custom `appData` definition. | No | `{ }`

</div>

> `@async`
> 
> `@returns` [AudioLevelObserver](#AudioLevelObserver)

```javascript
const audioLevelObserver = await router.createAudioLevelObserver(
  {
    maxEntries : 1,
    threshold  : -70,
    interval   : 2000
  });
```

#### router.canConsume({ producerId, rtpCapabilities })
{: #router-canConsume .code}

Whether the given RTP capabilities are valid to consume the given producer.

<div markdown="1" class="table-wrapper L3">

Argument          | Type    | Description  | Required | Default 
----------------- | ------- | ------------ | -------- | ----------
`producerId`      | String  | Producer id. | Yes |
`rtpCapabilities` | [RtpCapabilities](/documentation/v3/mediasoup/rtp-parameters-and-capabilities/#RtpCapabilities) | RTP capabilities of the potential consumer. | Yes |

</div>

> `@returns` Boolean

```javascript
if (router.canConsume({ producerId, rtpCapabilities }))
{
  // Consume the producer by calling transport.consume({ producerId, rtpCapabilities }).
}
```

#### router.updateMediaCodecs(mediaCodecs)
{: #router-updateMediaCodecs .code}

Updates the media codecs of the router. Once invoked, resulting [router.rtpCapabilities](#router-rtpCapabilities) change.

<div markdown="1" class="table-wrapper L3">

Argument          | Type    | Description  | Required | Default 
----------------- | ------- | ------------ | -------- | ----------
`mediaCodecs` | Array&lt;[RouterRtpCodecCapability](/documentation/v3/mediasoup/rtp-parameters-and-capabilities/#RouterRtpCodecCapability)&gt; | Router media codecs. | Yes |

</div>

```javascript
router.updateMediaCodecs(
  [
    {
      kind      : "audio",
      mimeType  : "audio/opus",
      clockRate : 48000,
      channels  : 2
    },
    {
      kind      : "video",
      mimeType  : "video/VP8",
      clockRate : 90000
    }
  ]);
```

<div markdown="1" class="note">
It throws a `TypeError` if the given media codecs are invalid, or an [UnsupportedError](#UnsupportedError) if any of them is not supported by mediasoup. In both cases the router media codecs are not changed.
</div>

</section>


### Events
{: #Router-events}

<section markdown="1">

#### router.on("workerclose", fn())
{: #router-on-workerclose .code}

Emitted when the worker this router belongs to is closed for whatever reason. The router itself is also closed. A ["routerclose"](#transport-on-routerclose) event is triggered in all its transports and a ["routerclose"](#rtpObserver-on-routerclose) event is triggered in all its RTP observers.

```javascript
router.on("workerclose", () =>
{
  console.log("worker closed so router closed");
});
```

#### router.on("listenererror", fn(eventName, error))
{: #router-on-listenererror .code}

Emitted when an event listener given by the application throws. The exception is silently ignored internally to not break the internal state. By listening to this event, the application can be aware of exceptions happening in its given event listeners.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description   
----------- | ------- | ----------------
`eventName` | String  | The name of the event.
`error`     | Error   | The error happening in the application given event listener.

</div>

</section>


### Observer Events
{: #Router-observer-events}

<section markdown="1">

<div markdown="1" class="note">
See the [Observer API](#observer-api) section below.
</div>

#### router.observer.on("close", fn())
{: #router-observer-on-close .code}

Emitted when the router is closed for whatever reason.

#### router.observer.on("newtransport", fn(transport))
{: #router-observer-on-newtransport .code}

Emitted when a new transport is created.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description   
----------- | ------- | ----------------
`transport` | [Transport](#Transport) | New transport.

</div>

```javascript
router.observer.on("newtransport", (transport) =>
{
  console.log("new transport created [id:%s]", transport.id);
});
```

#### router.observer.on("newrtpobserver", fn(rtpObserver))
{: #router-observer-on-newrtpobserver .code}

Emitted when a new RTP observer is created.

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description   
----------- | ------- | ----------------
`rtpObserver` | [RtpObserver](#RtpObserver) | New RTP observer.

</div>

```javascript
router.observer.on("newrtpobserver", (rtpObserver) =>
{
  console.log("new RTP observer created [id:%s]", rtpObserver.id);
});
```

</section>
