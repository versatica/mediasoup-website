---
title   : RTC Statistics
anchors : true
---


# RTC Statistics

The `getStats()` method of every mediasoup RTC class (transports, producers, consumers, data producers and data consumers) returns an array of stats objects.

The mediasoup stats are modeled after the [W3C WebRTC statistics](https://www.w3.org/TR/webrtc-stats/) and the [W3C WebRTC provisional statistics](https://w3c.github.io/webrtc-provisional-stats/), but they are not the same:

* Some stats types have no W3C counterpart and replace one with a different name: `tuple` replaces `candidate-pair`, and `data-producer` and `data-consumer` replace `data-channel`.
* Some stats types don't include every field the W3C defines for them, and some include custom fields.
* Some fields are in a different stats type than in the W3C, such as `availableOutgoingBitrate`, which the W3C defines in `candidate-pair` and mediasoup includes in `transport`.

The "W3C" column of each table says where each field comes from:

* **Yes**: The field is defined in the W3C WebRTC statistics.
* **Provisional**: The field is defined in the W3C WebRTC provisional statistics only.
* **Custom**: The field is specific to mediasoup.

The `timestamp` of every stats object is the time in milliseconds since the Unix epoch, comparable with `Date.now()` in Node.js. Unlike `Date.now()`, it doesn't jump if the system clock is changed while the worker is running.

----

* Will be replaced with the ToC
{: toc}


## Transport Statistics
{: #Transport-Statistics}

<section markdown="1">

The `getStats()` method of every transport ([WebRtcTransport](/documentation/v3/mediasoup/api/#WebRtcTransport), [PlainTransport](/documentation/v3/mediasoup/api/#PlainTransport), [PipeTransport](/documentation/v3/mediasoup/api/#PipeTransport) and [DirectTransport](/documentation/v3/mediasoup/api/#DirectTransport)) returns an array with:

* A [TransportStats](#TransportStats) object.
* A [TupleStats](#TupleStats) object for each tuple of the transport.
* A [CertificateStats](#CertificateStats) object for the local DTLS certificate and another one for the remote DTLS certificate, if any.
* A [SctpTransportStats](#SctpTransportStats) object, if the SCTP association is connected.

#### TransportStats (`type: 'transport'`)
{: #TransportStats .code}

Stats of a transport.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "transport". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`packetsReceived` | Number | Yes     | RTP, RTCP, DTLS and SCTP packets received. A packet is a UDP datagram or a framed TCP message, whatever it carries. Without network, an RTP or RTCP packet or a data message received through the API. STUN packets are not counted. | Yes
`packetsSent`   | Number  | Yes      | Packets sent, counted as in `packetsReceived`. | Yes
`bytesReceived` | Number  | Yes      | Bytes of the packets counted in `packetsReceived`, without IP, UDP or TCP headers. | Yes
`bytesSent`     | Number  | Yes      | Bytes of the packets counted in `packetsSent`, without IP, UDP or TCP headers. | Yes
`recvBitrate`   | Number  | Yes      | Bitrate of the bytes counted in `bytesReceived`, in bits per second. | Custom
`sendBitrate`   | Number  | Yes      | Bitrate of the bytes counted in `bytesSent`, in bits per second. | Custom
`rtpBytesReceived` | Number | Yes    | Bytes of the media RTP packets received, without retransmissions. Whole packet, SRTP tag included. | Custom
`rtpBytesSent`  | Number  | Yes      | Bytes of the media RTP packets sent, without retransmissions nor probation packets. Whole packet, SRTP tag included. | Custom
`recvRtpBitrate` | Number | Yes      | Bitrate of the bytes counted in `rtpBytesReceived`, in bits per second. | Custom
`sendRtpBitrate` | Number | Yes      | Bitrate of the bytes counted in `rtpBytesSent`, in bits per second. | Custom
`retransmittedRtpBytesReceived` | Number | Yes | Bytes of the retransmitted RTP packets received, with or without RTX. Whole packet, SRTP tag included. | Custom
`retransmittedRtpBytesSent` | Number | Yes | Bytes of the retransmitted RTP packets sent, with or without RTX. Whole packet, SRTP tag included. | Custom
`recvRetransmittedRtpBitrate` | Number | Yes | Bitrate of the bytes counted in `retransmittedRtpBytesReceived`, in bits per second. | Custom
`sendRetransmittedRtpBitrate` | Number | Yes | Bitrate of the bytes counted in `retransmittedRtpBytesSent`, in bits per second. | Custom
`probationRtpBytesSent` | Number | Yes | Bytes of the RTP probation packets sent by the bandwidth estimator. Whole packet, SRTP tag included. | Custom
`sendProbationRtpBitrate` | Number | Yes | Bitrate of the bytes counted in `probationRtpBytesSent`, in bits per second. | Custom
`availableOutgoingBitrate` | Number | No (only with bandwidth estimation) | Outgoing bitrate estimated by the bandwidth estimator, in bits per second, including IP, UDP or TCP headers and SRTP tag. The W3C defines it in `candidate-pair`. | Yes
`availableIncomingBitrate` | Number | No (only with RTP streams that carry the "abs-send-time" header extension) | Incoming bitrate estimated by mediasoup, in bits per second, the one it announces to the sender in REMB. The W3C defines it in `candidate-pair`. | Yes
`roundTripTime` | Number  | No (not until the first measurement) | Last round trip time measured with RTCP, in seconds. | Custom
`iceRole`       | String  | No (only with ICE) | ICE role ("controlled" or "controlling"). | Yes
`iceLocalUsernameFragment` | String | No (only with ICE) | Local ICE username fragment. | Yes
`iceState`      | String  | No (only with ICE) | ICE state ("new", "connected", "completed", "disconnected" or "closed"). | Yes
`selectedTupleId` | String | No (only with ICE, once a tuple is selected) | Id of the [TupleStats](#TupleStats) object selected by ICE. It replaces the W3C `selectedCandidatePairId`. | Custom
`selectedTupleChanges` | Number | No (only with ICE) | Times the tuple selected by ICE has changed, including going from none to one and back. It replaces the W3C `selectedCandidatePairChanges`. | Custom
`dtlsState`     | String  | No (only with DTLS) | DTLS state ("new", "connecting", "connected", "failed" or "closed"). | Yes
`dtlsRole`      | String  | No (only with DTLS) | DTLS role ("client", "server", or "unknown" until it is negotiated). | Yes
`tlsVersion`    | String  | No (only with DTLS, after the handshake) | Negotiated DTLS version, as the hexadecimal of its two bytes ("FEFD" for DTLS 1.2, "FEFC" for DTLS 1.3). | Yes
`dtlsCipher`    | String  | No (only with DTLS, after the handshake) | Negotiated DTLS cipher suite, IANA name. | Yes
`tlsGroup`      | String  | No (only with DTLS, after the handshake) | Group used in the DTLS key exchange, IANA name. The W3C stats also define it, but as the IANA value of the group (a number). | Provisional
`localCertificateId` | String | No (only with DTLS) | Id of the [CertificateStats](#CertificateStats) object of the local certificate. | Yes
`remoteCertificateId` | String | No (only with DTLS, after the handshake) | Id of the [CertificateStats](#CertificateStats) object of the remote certificate. | Yes
`srtpCipher`    | String  | No (only with SRTP) | Name of the DTLS-SRTP protection profile in use ("SRTP_AES128_CM_HMAC_SHA1_80", "SRTP_AES128_CM_HMAC_SHA1_32", "SRTP_AEAD_AES_128_GCM" or "SRTP_AEAD_AES_256_GCM"). | Yes
`sctpState`     | String  | No (only with SCTP) | State of the SCTP association ("new", "connecting", "connected", "failed" or "closed"). | Custom

</div>

#### TupleStats (`type: 'tuple'`)
{: #TupleStats .code}

Stats of a tuple of a transport, with its local and remote addresses and ports and its protocol. It replaces the W3C `candidate-pair`.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "tuple". | Custom
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object. | Custom
`localAddress`  | String  | Yes      | Local IP, or the announced address if any. | Custom
`localPort`     | Number  | Yes      | Local port. | Custom
`remoteIp`      | String  | Yes      | Remote IP. | Custom
`remotePort`    | Number  | Yes      | Remote port. | Custom
`protocol`      | String  | Yes      | Transport protocol ("udp" or "tcp"). | Custom
`rtcp`          | Boolean | No (only in a transport with RTCP not multiplexed) | Whether this tuple carries RTCP only. | Custom

</div>

#### CertificateStats (`type: 'certificate'`)
{: #CertificateStats .code}

Stats of a DTLS certificate of a WebRtcTransport, the local one or the one of the remote endpoint.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "certificate". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`fingerprint`   | String  | Yes      | Fingerprint of the certificate. | Yes
`fingerprintAlgorithm` | String | Yes | Hash function used to compute the fingerprint. | Yes
`base64Certificate` | String | Yes   | Certificate in DER format, encoded in base64. | Yes

</div>

#### SctpTransportStats (`type: 'sctp-transport'`)
{: #SctpTransportStats .code}

Stats of the SCTP association of a transport. Only present while the SCTP association is connected.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "sctp-transport". | Provisional
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object. | Provisional
`state`         | String  | Yes      | State of the SCTP association. Always "connected". | Custom
`smoothedRoundTripTime` | Number | No (not until the first round trip time measurement) | Smoothed round trip time, in seconds. | Provisional
`congestionWindow` | Number | Yes    | Congestion window, in bytes. | Provisional
`receiverWindow` | Number | Yes      | Receiver window last announced by the remote peer, in bytes. | Provisional
`mtu`           | Number  | Yes      | Maximum size of an SCTP packet, in bytes. It doesn't include DTLS, TURN, UDP or IP headers. | Provisional
`unackData`     | Number  | Yes      | Number of DATA chunks sent and not acknowledged yet. | Provisional
`packetsSent`   | Number  | Yes      | SCTP packets sent. | Custom
`packetsReceived` | Number | Yes     | SCTP packets received. | Custom
`messagesSent`  | Number  | Yes      | Messages sent. | Custom
`messagesReceived` | Number | Yes    | Messages received. | Custom
`retransmittedPacketsSent` | Number | Yes | SCTP packets that contain retransmitted DATA chunks. | Custom
`retransmittedBytesSent` | Number | Yes | Bytes of retransmitted DATA chunks, including their chunk headers but not the SCTP packet headers. | Custom

</div>

</section>


## Producer Statistics
{: #Producer-Statistics}

<section markdown="1">

The `getStats()` method of a [Producer](/documentation/v3/mediasoup/api/#Producer) returns an array with:

* An [InboundRtpStats](#InboundRtpStats) object for each RTP stream received by the Producer.
* A [RemoteOutboundRtpStats](#RemoteOutboundRtpStats) object for each RTP stream whose sender has sent a Sender Report.
* A [CodecStats](#Producer-CodecStats) object for each codec of those RTP streams.

#### InboundRtpStats (`type: 'inbound-rtp'`)
{: #InboundRtpStats .code}

Stats of an RTP stream received by a Producer.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "inbound-rtp". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`ssrc`          | Number  | Yes      | SSRC of the stream. | Yes
`kind`          | String  | Yes      | Media kind of the stream ("audio" or "video"). | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object. | Yes
`codecId`       | String  | Yes      | Id of the [CodecStats](#Producer-CodecStats) object of the stream. | Yes
`remoteId`      | String  | No (not until the first Sender Report is received) | Id of the [RemoteOutboundRtpStats](#RemoteOutboundRtpStats) object of the stream. | Yes
`mid`           | String  | No (only if the Producer has a MID) | MID of the Producer. | Yes
`rid`           | String  | No (only if the stream has a RID) | RID of the stream. | Custom
`rtxSsrc`       | Number  | No (only with RTX) | SSRC of the RTX stream. | Yes
`packetsReceived` | Number | Yes     | RTP packets received, retransmissions included. | Yes
`bytesReceived` | Number  | Yes      | RTP payload bytes of the packets received. | Yes
`headerBytesReceived` | Number | Yes | RTP header and padding bytes of the packets received. | Yes
`packetsLost`   | Number  | Yes      | Packets expected minus packets received. | Yes
`fractionLost`  | Number  | Yes      | Fraction of packets lost in the last interval, from 0 to 1. | Custom
`jitter`        | Number  | Yes      | Interarrival jitter, in seconds. | Yes
`packetsDiscarded` | Number | Yes    | Packets discarded for arriving too late or too early, RTX included. | Yes
`packetsFailedDecryption` | Number | Yes | SRTP packets of this stream, RTX included, that failed to be decrypted. They are not counted in any other field. Always 0 without SRTP. | Provisional
`retransmittedPacketsReceived` | Number | No (only with RTX) | Retransmitted packets received. | Yes
`retransmittedBytesReceived` | Number | No (only with RTX) | Payload bytes of the retransmitted packets received. | Yes
`packetsRepaired` | Number | Yes     | Lost packets recovered by a retransmission. | Provisional
`nackCount`     | Number  | Yes      | NACK packets sent. | Yes
`pliCount`      | Number  | Yes      | PLI packets sent. | Yes
`firCount`      | Number  | Yes      | FIR packets sent. | Yes
`lastPacketReceivedTimestamp` | Number | No (not until the first packet) | Time at which the last packet was received, in milliseconds since the Unix epoch. | Yes
`voiceActivityFlag` | Boolean | No (only in audio streams) | V bit of the "ssrc-audio-level" header extension in the last packet that carried it. | Provisional
`score`         | Number  | Yes      | Quality score of the stream, from 0 to 10. | Custom
`recvBitrate`   | Number  | Yes      | Bitrate received, in bits per second. | Custom
`recvBitrateByLayer` | Object | No (only with several layers) | Bitrate received by layer ("spatial.temporal"), in bits per second. | Custom

</div>

#### RemoteOutboundRtpStats (`type: 'remote-outbound-rtp'`)
{: #RemoteOutboundRtpStats .code}

Stats of an RTP stream received by a Producer, as reported by its sender in RTCP Sender Reports. Not present until the first Sender Report is received.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "remote-outbound-rtp". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`ssrc`          | Number  | Yes      | SSRC of the stream. | Yes
`kind`          | String  | Yes      | Media kind of the stream ("audio" or "video"). | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object. | Yes
`codecId`       | String  | Yes      | Id of the [CodecStats](#Producer-CodecStats) object of the stream. | Yes
`localId`       | String  | Yes      | Id of the [InboundRtpStats](#InboundRtpStats) object of the stream. | Yes
`packetsSent`   | Number  | Yes      | Packets sent, as reported in the last Sender Report. | Yes
`bytesSent`     | Number  | Yes      | Payload bytes sent, as reported in the last Sender Report. | Yes
`remoteTimestamp` | Number | No (only if the sender reported an NTP time) | NTP time of the last Sender Report, in milliseconds since the Unix epoch. | Yes
`reportsSent`   | Number  | Yes      | Sender Reports received. | Yes
`roundTripTime` | Number  | No (not until the first measurement) | Last round trip time measured from DLRR reports, in seconds. | Yes
`totalRoundTripTime` | Number | No (not until the first measurement) | Sum of all the round trip times measured, in seconds. | Yes
`roundTripTimeMeasurements` | Number | No (not until the first measurement) | Number of round trip times measured. | Yes

</div>

#### CodecStats (`type: 'codec'`)
{: #Producer-CodecStats .code}

Stats of a codec used by the Producer.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "codec". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object of the transport the codec is used in. | Yes
`payloadType`   | Number  | Yes      | Payload type of the codec. | Yes
`mimeType`      | String  | Yes      | Codec MIME media type/subtype, such as "video/VP8". | Yes
`clockRate`     | Number  | Yes      | Clock rate of the codec, in Hz. | Yes
`channels`      | Number  | No (only in audio codecs) | Number of channels (mono=1, stereo=2). | Yes
`sdpFmtpLine`   | String  | No (only if the codec has parameters) | Codec parameters as in the "a=fmtp" line of the SDP. | Yes

</div>

</section>


## Consumer Statistics
{: #Consumer-Statistics}

<section markdown="1">

The `getStats()` method of a [Consumer](/documentation/v3/mediasoup/api/#Consumer) returns an array with:

* An [OutboundRtpStats](#OutboundRtpStats) object for each RTP stream sent by the Consumer.
* A [RemoteInboundRtpStats](#RemoteInboundRtpStats) object for each RTP stream whose receiver has sent a Receiver Report.
* A [CodecStats](#Consumer-CodecStats) object for each codec of those RTP streams.

#### OutboundRtpStats (`type: 'outbound-rtp'`)
{: #OutboundRtpStats .code}

Stats of an RTP stream sent by a Consumer.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "outbound-rtp". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`ssrc`          | Number  | Yes      | SSRC of the stream. | Yes
`kind`          | String  | Yes      | Media kind of the stream ("audio" or "video"). | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object. | Yes
`codecId`       | String  | Yes      | Id of the [CodecStats](#Consumer-CodecStats) object of the stream. | Yes
`remoteId`      | String  | No (not until the first Receiver Report is received) | Id of the [RemoteInboundRtpStats](#RemoteInboundRtpStats) object of the stream. | Yes
`mid`           | String  | No (only if the Consumer has a MID) | MID of the Consumer. | Yes
`rid`           | String  | No (only if the stream has a RID) | RID of the stream. | Yes
`rtxSsrc`       | Number  | No (only with RTX) | SSRC of the RTX stream. | Yes
`active`        | Boolean | Yes      | Whether the Consumer is sending the stream. | Yes
`scalabilityMode` | String | No (only in video streams) | Scalability mode of the encoding of the stream. | Yes
`lastPacketSentTimestamp` | Number | No (not until the first packet) | Time at which the last packet was sent, in milliseconds since the Unix epoch. | Provisional
`voiceActivityFlag` | Boolean | No (only in audio streams) | V bit of the "ssrc-audio-level" header extension in the last packet sent that carried it. | Provisional
`packetsSent`   | Number  | Yes      | RTP packets sent, retransmissions included. | Yes
`bytesSent`     | Number  | Yes      | RTP payload bytes of the packets sent. | Yes
`headerBytesSent` | Number | Yes     | RTP header and padding bytes of the packets sent. | Yes
`retransmittedPacketsSent` | Number | Yes | Packets retransmitted because of NACK packets received. | Yes
`retransmittedBytesSent` | Number | Yes | Payload bytes of the packets retransmitted. | Yes
`packetsDiscardedOnSend` | Number | Yes | Packets of this stream, retransmissions included, that the socket did not take when sending them. | Provisional
`bytesDiscardedOnSend` | Number | Yes | Payload bytes of the same packets as `packetsDiscardedOnSend`. | Provisional
`nackCount`     | Number  | Yes      | NACK packets received. | Yes
`pliCount`      | Number  | Yes      | PLI packets received. | Yes
`firCount`      | Number  | Yes      | FIR packets received. | Yes
`score`         | Number  | Yes      | Quality score of the stream, from 0 to 10. | Custom
`sendBitrate`   | Number  | Yes      | Bitrate sent, in bits per second. | Custom

</div>

#### RemoteInboundRtpStats (`type: 'remote-inbound-rtp'`)
{: #RemoteInboundRtpStats .code}

Stats of an RTP stream sent by a Consumer, as reported by its receiver in RTCP Receiver Reports. The packets lost before reaching the Consumer are left out, so the losses are only those between the Consumer and the receiver. Not present until the first Receiver Report is received.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "remote-inbound-rtp". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`ssrc`          | Number  | Yes      | SSRC of the stream. | Yes
`kind`          | String  | Yes      | Media kind of the stream ("audio" or "video"). | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object. | Yes
`codecId`       | String  | Yes      | Id of the [CodecStats](#Consumer-CodecStats) object of the stream. | Yes
`localId`       | String  | Yes      | Id of the [OutboundRtpStats](#OutboundRtpStats) object of the stream. | Yes
`packetsReceived` | Number | Yes     | Packets the receiver got, out of the packets this stream sent. | Yes
`packetsLost`   | Number  | Yes      | Packets lost between the Consumer and the receiver. | Yes
`fractionLost`  | Number  | Yes      | Fraction of packets lost between the Consumer and the receiver in the last Receiver Report, from 0 to 1. | Yes
`reportsReceived` | Number | Yes     | Receiver Reports received. | Provisional
`jitter`        | Number  | Yes      | Interarrival jitter reported by the receiver, in seconds. | Yes
`roundTripTime` | Number  | No (not until the first measurement) | Last round trip time measured from Receiver Reports, in seconds. | Yes
`totalRoundTripTime` | Number | No (not until the first measurement) | Sum of all the round trip times measured, in seconds. | Yes
`roundTripTimeMeasurements` | Number | No (not until the first measurement) | Number of round trip times measured. | Yes

</div>

#### CodecStats (`type: 'codec'`)
{: #Consumer-CodecStats .code}

Stats of a codec used by the Consumer.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "codec". | Yes
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`transportId`   | String  | Yes      | Id of the [TransportStats](#TransportStats) object of the transport the codec is used in. | Yes
`payloadType`   | Number  | Yes      | Payload type of the codec. | Yes
`mimeType`      | String  | Yes      | Codec MIME media type/subtype, such as "video/VP8". | Yes
`clockRate`     | Number  | Yes      | Clock rate of the codec, in Hz. | Yes
`channels`      | Number  | No (only in audio codecs) | Number of channels (mono=1, stereo=2). | Yes
`sdpFmtpLine`   | String  | No (only if the codec has parameters) | Codec parameters as in the "a=fmtp" line of the SDP. | Yes

</div>

</section>


## DataProducer Statistics
{: #DataProducer-Statistics}

<section markdown="1">

The `getStats()` method of a [DataProducer](/documentation/v3/mediasoup/api/#DataProducer) returns an array with a [DataProducerStats](#DataProducerStats) object.

#### DataProducerStats (`type: 'data-producer'`)
{: #DataProducerStats .code}

Stats of a DataProducer. It replaces the W3C `data-channel`.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "data-producer". | Custom
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`label`         | String  | Yes      | Label of the DataProducer. | Yes
`protocol`      | String  | Yes      | Subprotocol of the DataProducer. | Yes
`sctpStreamId`  | Number  | No (not in DataProducers of type "direct") | SCTP stream id. The W3C names it `dataChannelIdentifier`. | Custom
`sctpState`     | String  | No (not in DataProducers of type "direct") | State of the SCTP association of the transport ("new", "connecting", "connected", "failed" or "closed"). | Custom
`messagesReceived` | Number | Yes    | Messages received. | Yes
`bytesReceived` | Number  | Yes      | Bytes of the payload of the messages received. | Yes

</div>

</section>


## DataConsumer Statistics
{: #DataConsumer-Statistics}

<section markdown="1">

The `getStats()` method of a [DataConsumer](/documentation/v3/mediasoup/api/#DataConsumer) returns an array with a [DataConsumerStats](#DataConsumerStats) object.

#### DataConsumerStats (`type: 'data-consumer'`)
{: #DataConsumerStats .code}

Stats of a DataConsumer. It replaces the W3C `data-channel`.

<div markdown="1" class="table-wrapper L4">

Field           | Type    | Required | Description   | W3C
--------------- | ------- | -------- | ------------- | -------
`id`            | String  | Yes      | Identifier of the stats object, unique within its `getStats()` result. | Yes
`type`          | String  | Yes      | "data-consumer". | Custom
`timestamp`     | Number  | Yes      | Time at which the stats object was generated, in milliseconds since the Unix epoch. | Yes
`label`         | String  | Yes      | Label of the DataConsumer. | Yes
`protocol`      | String  | Yes      | Subprotocol of the DataConsumer. | Yes
`sctpStreamId`  | Number  | No (not in DataConsumers of type "direct") | SCTP stream id. The W3C names it `dataChannelIdentifier`. | Custom
`sctpState`     | String  | No (not in DataConsumers of type "direct") | State of the SCTP association of the transport ("new", "connecting", "connected", "failed" or "closed"). | Custom
`messagesSent`  | Number  | Yes      | Messages sent. | Yes
`bytesSent`     | Number  | Yes      | Bytes of the payload of the messages sent. | Yes
`bufferedAmount` | Number | Yes      | Bytes queued in the SCTP stream, not sent yet. | Custom

</div>

</section>


## Examples
{: #Examples}

Stats of a WebRtcTransport with ICE, DTLS and SCTP connected, RTP sent and received, and bandwidth estimation with transport-cc in both directions:

```javascript
const stats = await webRtcTransport.getStats();

// =>
[
  {
    "id": "transport-a00746bd-0758-4dfc-9f5f-c0ad4eb326d5",
    "type": "transport",
    "timestamp": 1798012345678,
    "packetsReceived": 48231,
    "packetsSent": 39517,
    "bytesReceived": 52893415,
    "bytesSent": 37120642,
    "recvBitrate": 1854320,
    "sendBitrate": 1302816,
    "rtpBytesReceived": 51204873,
    "rtpBytesSent": 35873291,
    "recvRtpBitrate": 1796512,
    "sendRtpBitrate": 1254080,
    "retransmittedRtpBytesReceived": 418237,
    "retransmittedRtpBytesSent": 295614,
    "recvRetransmittedRtpBitrate": 14720,
    "sendRetransmittedRtpBitrate": 10368,
    "probationRtpBytesSent": 186430,
    "sendProbationRtpBitrate": 0,
    "availableOutgoingBitrate": 2468750,
    "roundTripTime": 0.034,
    "iceRole": "controlled",
    "iceLocalUsernameFragment": "r3h8kq2m5vxz9tbn",
    "iceState": "completed",
    "selectedTupleId": "tuple-ice-k3d9x2qa",
    "selectedTupleChanges": 1,
    "dtlsState": "connected",
    "dtlsRole": "server",
    "tlsVersion": "FEFD",
    "dtlsCipher": "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256",
    "tlsGroup": "x25519",
    "localCertificateId": "certificate-82:5A:68:3D:36:C3:0A:DE:AF:E7:32:43:D2:88:83:57:AC:2D:65:E5:80:C4:B6:FB:AF:1A:A0:21:9F:6D:0C:AD",
    "remoteCertificateId": "certificate-1E:C4:72:9A:0B:5D:E3:68:F1:24:9C:7B:A6:D0:35:8E:42:BF:17:C9:6A:03:E8:5F:D2:94:7C:1B:A5:60:38:EB",
    "srtpCipher": "SRTP_AES128_CM_HMAC_SHA1_80",
    "sctpState": "connected"
  },
  {
    "id": "tuple-ice-k3d9x2qa",
    "type": "tuple",
    "timestamp": 1798012345678,
    "transportId": "transport-a00746bd-0758-4dfc-9f5f-c0ad4eb326d5",
    "localAddress": "11.22.33.44",
    "localPort": 40236,
    "remoteIp": "55.66.77.88",
    "remotePort": 52320,
    "protocol": "udp"
  },
  {
    "id": "certificate-82:5A:68:3D:36:C3:0A:DE:AF:E7:32:43:D2:88:83:57:AC:2D:65:E5:80:C4:B6:FB:AF:1A:A0:21:9F:6D:0C:AD",
    "type": "certificate",
    "timestamp": 1798012345678,
    "fingerprint": "82:5A:68:3D:36:C3:0A:DE:AF:E7:32:43:D2:88:83:57:AC:2D:65:E5:80:C4:B6:FB:AF:1A:A0:21:9F:6D:0C:AD",
    "fingerprintAlgorithm": "sha-256",
    "base64Certificate": "MIIBfjCCASSgAwIBAgIUPq3m1Yl0uZk8cJwH7XbV2eRqT5gwCgYIKoZIzj0EAwIwFDESMBAGA1UEAwwJbWVkaWFzb3VwMB4XDTI2MTIwMTAwMDAwMFoXDTI3MTIwMTAwMDAwMFowFDESMBAGA1UEAwwJbWVkaWFzb3VwMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE7k3vQ2pX9yLbH4sRfN1aJcW8mT0uGdZqE5xYhK2oV6tB3nPjS9fA1rLwCe4MgD8iUzO7bXyQ0hNvR5aTlKs6JqNTMFEwHQYDVR0OBBYEFM2a9xQ7cP1bE3kZr0yWvN8tHjL4MB8GA1UdIwQYMBaAFM2a9xQ7cP1bE3kZr0yWvN8tHjL4MA8GA1UdEwEB/wQFMAMBAf8wCgYIKoZIzj0EAwIDSAAwRQIhAKr7zQ1mN3bV9cX0yT4pL8sW2uE6fJ5gH1aD0kO9iRtZAiB3nM6qP8xV2cL0yK7tR4sJ9uE1fW5gB3aH6dN0oQ2iXw=="
  },
  {
    "id": "certificate-1E:C4:72:9A:0B:5D:E3:68:F1:24:9C:7B:A6:D0:35:8E:42:BF:17:C9:6A:03:E8:5F:D2:94:7C:1B:A5:60:38:EB",
    "type": "certificate",
    "timestamp": 1798012345678,
    "fingerprint": "1E:C4:72:9A:0B:5D:E3:68:F1:24:9C:7B:A6:D0:35:8E:42:BF:17:C9:6A:03:E8:5F:D2:94:7C:1B:A5:60:38:EB",
    "fingerprintAlgorithm": "sha-256",
    "base64Certificate": "MIIBFTCBvKADAgECAgkA2xK7qVb3mT0wCgYIKoZIzj0EAwIwETEPMA0GA1UEAwwGV2ViUlRDMB4XDTI2MTIyMjAwMDAwMFoXDTI3MDEyMjAwMDAwMFowETEPMA0GA1UEAwwGV2ViUlRDMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEq9Lm2xV7cT0bN4sK8yR1fJ6wE3uP5gH9aD2kO0iZtX7nM3qQ8xV1cL4yK6tR9sJ0uE2fW7gB5aH3dN1oQ4iXjAKBggqhkjOPQQDAgNIADBFAiEAy3mN8qP1xV6cL2yK9tR0sJ7uE4fW1gB8aH5dN3oQ6iUCIHm2xV9cT4bN1sK7yR0fJ3wE6uP8gH2aD5kO1iZtX0nM"
  },
  {
    "id": "sctp-transport-a00746bd-0758-4dfc-9f5f-c0ad4eb326d5",
    "type": "sctp-transport",
    "timestamp": 1798012345678,
    "transportId": "transport-a00746bd-0758-4dfc-9f5f-c0ad4eb326d5",
    "state": "connected",
    "smoothedRoundTripTime": 0.036,
    "congestionWindow": 47520,
    "receiverWindow": 262144,
    "mtu": 1191,
    "unackData": 0,
    "packetsSent": 1284,
    "packetsReceived": 1317,
    "messagesSent": 942,
    "messagesReceived": 958,
    "retransmittedPacketsSent": 3,
    "retransmittedBytesSent": 1872
  }
]
```
