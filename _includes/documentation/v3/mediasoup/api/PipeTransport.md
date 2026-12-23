## PipeTransport
{: #PipeTransport}

<section markdown="1">

> `@inherits` [Transport](#Transport)

A pipe transport represents a network path through which RTP, RTCP (optionally secured with SRTP) and SCTP (DataChannel) is transmitted. Pipe transports are intented to intercommunicate two [Router](#Router) instances collocated on the same host or on separate hosts.

<div markdown="1" class="note">
When calling [consume()](#transport-consume) on a pipe transport, all RTP streams of the [Producer](#Producer) are transmitted verbatim (in contrast to what happens in [WebRtcTransport](#WebRtcTransport) and [PlainTransport](#PlainTransport) in which a single and continuos RTP stream is sent to the consuming endpoint).
</div>

</section>


### Dictionaries
{: #PipeTransport-dictionaries}

<section markdown="1">

#### PipeTransportOptions
{: #PipeTransportOptions .code}

<div markdown="1" class="table-wrapper L3">

Field         | Type    | Description   | Required | Default
------------- | ------- | ------------- | -------- | ---------
`listenInfo`  | [TransportListenInfo](#TransportListenInfo)| Listening information. | Yes |
`enableSctp`  | Boolean | Create a SCTP association. | No | `false`
`maxSendMessageSize` | Number | Maximum allowed size for SCTP messages sent by data consumers (in bytes). | No | 262144
`maxReceiveMessageSize` | Number | Maximum allowed size for SCTP messages received by data producers (in bytes). | No | 262144
`sctpSendBufferSize` | Number | Maximum SCTP send buffer used by data consumers (in bytes). It must be greater than 0. | No | 2000000
`sctpPerStreamSendQueueLimit` | Number | Per stream send queue size limit. Similar to `sctpSendBufferSize`, but limiting the size of individual streams. It must be greater than 0. | No | 2000000
`sctpMaxReceiverWindowBufferSize` | Number | Maximum received window buffer size (in bytes). This should be a bit larger than the largest sized message you want to be able to receive. Minimum 65536. | No | 5242880
`sctpDefaultStreamBufferedAmountLowThreshold` | Number | Default stream buffered amount low threshold (in bytes). When the buffered amount of a data consumer stream drops to or below this value, the 'bufferedamountlow' event is emitted. It must be lower than `sctpPerStreamSendQueueLimit`. | No | 1024
`sctpZeroChecksum` | [SctpZeroChecksum](#SctpZeroChecksum) | SCTP Zero Checksum alternate error detection method to announce. It only takes effect if the paired `pipeTransport` announces the same one. | No | "none"
`enableRtx`   | Boolean | Enable RTX and NACK for RTP retransmission. Useful if both `pipeTransports` run in different hosts. If enabled, the paired `pipeTransport` must also enable this setting. | No | `false`
`enableSrtp`  | Boolean | Enable SRTP to encrypt RTP and RTCP. If enabled, the paired `pipeTransport` must also enable this setting. | No | `false`
`appData`     | [AppData](#AppData) | Custom application data. | No | `{ }`

</div>

#### PipeConsumerOptions
{: #PipeConsumerOptions .code}

<div markdown="1" class="table-wrapper L3">

Field         | Type    | Description   | Required | Default
------------- | ------- | ------------- | -------- | ---------
`producerId`  | String  | The id of the producer to consume. | Yes |
`appData`     | [AppData](#AppData) | Custom application data. | No | `{ }`

</div>

</section>


### Properties
{: #PipeTransport-properties}

<section markdown="1">

See also [Transport Properties](#Transport-properties).

#### pipeTransport.tuple
{: #pipeTransport-tuple .code}

The transport tuple. It refers to both RTP and RTCP since pipe transports use RTCP-mux by design.

<div markdown="1" class="note">
* Once the pipe transport is created, `transport.tuple` will contain information about its `localAddress`, `localPort` and `protocol`.
* Information about `remoteIp` and `remotePort` will be set after calling `connect()` method.
</div>

> `@type` [TransportTuple](#TransportTuple), read only

#### pipeTransport.sctpParameters
{: #pipeTransport-sctpParameters .code}

Local SCTP parameters. Or `undefined` if SCTP is not enabled.

> `@type` [SctpParameters](/documentation/v3/mediasoup/sctp-parameters/#SctpParameters), read only

#### pipeTransport.sctpState
{: #pipeTransport-sctpState .code}

Current SCTP state. Or `undefined` if SCTP is not enabled.

> `@type` [SctpState](#SctpState), read only

#### pipeTransport.sctpNegotiatedCapabilities
{: #pipeTransport-sctpNegotiatedCapabilities .code}

SCTP capabilities negotiated with the remote endpoint. Or `undefined` if the SCTP association is not connected.

> `@type` [SctpNegotiatedCapabilities](/documentation/v3/mediasoup/sctp-parameters/#SctpNegotiatedCapabilities), read only

#### pipeTransport.srtpParameters
{: #pipeTransport-srtpParameters .code}

Local SRTP parameters representing the crypto suite and key material used to encrypt sending RTP and RTCP. Those parameters must be given to the paired `pipeTransport` in the `connect()` method.

> `@type` [SrtpParameters](/documentation/v3/mediasoup/srtp-parameters/#SrtpParameters), read only

</section>


### Methods
{: #PipeTransport-methods}

<section markdown="1">

See also [Transport Methods](#Transport-methods).

#### pipeTransport.connect({ ip, port, srtpParameters })
{: #pipeTransport-connect .code}

Provides the pipe RTP transport with the remote parameters.

<div markdown="1" class="table-wrapper L3">

Argument   | Type    | Description | Required | Default 
---------- | ------- | ----------- | -------- | ----------
`ip`       | String  | Remote IPv4 or IPv6.   | Yes |
`port`     | Number  | Remote port.           | Yes |
`srtpParameters` | [SrtpParameters](/documentation/v3/mediasoup/srtp-parameters/#SrtpParameters) | SRTP parameters used by the paired `pipeTransport` to encrypt its RTP and RTCP. | No |

</div>

> `@async`
> 
> `@overrides`

```javascript
await pipeTransport.connect(
  {
    ip             : '1.2.3.4',
    port           : 9999,
    srtpParameters :
    {
      cryptoSuite : 'AEAD_AES_256_GCM',
      keyBase64   : 'YTdjcDBvY2JoMGY5YXNlNDc0eDJsdGgwaWRvNnJsamRrdG16aWVpZHphdHo='
    }
  });
```

#### pipeTransport.consume&lt;ConsumerAppData&gt;(options)
{: #pipeTransport-consume .code}

Creates a pipe consumer, which sends all the RTP streams of the given producer to the paired `pipeTransport`. Its [type](#consumer-type) is "pipe".

<div markdown="1" class="table-wrapper L3">

Argument    | Type    | Description | Required | Default 
----------- | ------- | ----------- | -------- | ----------
`options`   | [PipeConsumerOptions](#PipeConsumerOptions) | Pipe consumer options. | Yes |

</div>

<div markdown="1" class="table-wrapper L3">

TypeScript argument | Type    | Description | Required | Default 
------------------- | ------- | ----------- | -------- | ----------
`ConsumerAppData` | [AppData](#AppData) | Custom `appData` definition. | No | `{ }`

</div>

> `@async`
> 
> `@overrides`
> 
> `@returns` [Consumer](#Consumer)

```javascript
const consumer = await pipeTransport.consume({ producerId: "a7a955cf-fe67-4327-bd98-bbd85d7e2ba3" });
```

</section>


### Events
{: #PipeTransport-events}

<section markdown="1">

See also [Transport Events](#Transport-events).

#### pipeTransport.on("sctpstatechange", fn(sctpState))
{: #pipeTransport-on-sctpstatechange .code}

Emitted when the transport SCTP state changes.

<div markdown="1" class="table-wrapper L3">

Argument | Type    | Description   
----------------- | ------- | ----------------
`sctpState`       | [SctpState](#SctpState) | The new SCTP state.

</div>

</section>


### Observer Events
{: #PipeTransport-observer-events}

<section markdown="1">

See also [Transport Observer Events](#Transport-observer-events).

#### pipeTransport.observer.on("sctpstatechange", fn(sctpState))
{: #pipeTransport-observer-on-sctpstatechange .code}

Same as the [sctpstatechange](#pipeTransport-on-sctpstatechange) event.

</section>
