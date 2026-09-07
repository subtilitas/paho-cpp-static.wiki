# API reference

Generated from the header comments in `include/mqtt/` by Doxygen on every
push. If something here disagrees with the headers, the headers win and
this page is stale — please open an issue.

For how the pieces fit together, start with [Architecture](Architecture);
for what you have to implement, see the [Porting guide](Porting).

## `mqtt::Client`

A single-threaded MQTT 3.1.1 client that allocates nothing after construction.

Every buffer and table is a member array sized from `Cfg`, so `sizeof(Client<Cfg>)` is the complete RAM cost and an instance can live in `.bss` on a target with no heap linked at all. Drive it by calling step() regularly; it never blocks and never calls back into itself.

- *Template parameter* `Cfg` — A configuration type, typically derived from DefaultConfig. See config.hpp for the capacities it must supply.

```cpp
struct MyConfig : mqtt::DefaultConfig
{
    static constexpr size_t rx_buffer_size = 2048;
};

static MyTransport            transport;
static MyClock                clock;
static mqtt::Client<MyConfig> client{transport, clock};
```

### Members

#### `MessageHandler`

```cpp
using mqtt::Client< Cfg >::MessageHandler = detail::Handler<void(const Message&)>
```

Handler for a received message.

The message's topic and payload are views into the receive buffer and are valid only for the call.

Handlers run inside step(), while the subscription table is being walked. What a handler may do to the client:

- 

publish(), and every introspection accessor: fine.

- 

disconnect() and abort(): fine. The session ends, and the rest of this step() is abandoned.

- 

subscribe() and unsubscribe(): no. They mutate the table being walked. Set a flag and act on it after step() returns.

- 

step(): refused, returning Error::Reentrant. It would re-drain the same bytes and re-enter this handler, without bound.

Ending the session from a handler is supported rather than merely tolerated: abort() exists so a handler can drop the connection and let the broker publish the will, which is what a handler does on receiving a shutdown command.

#### `ConnectHandler`

```cpp
using mqtt::Client< Cfg >::ConnectHandler = detail::Handler<void(const ConnackInfo&)>
```

Handler invoked once the broker has accepted the CONNECT.

#### `DisconnectHandler`

```cpp
using mqtt::Client< Cfg >::DisconnectHandler = detail::Handler<void(Error)>
```

Handler invoked when a session ends, with the reason it ended.

#### `DeliveryHandler`

```cpp
using mqtt::Client< Cfg >::DeliveryHandler = detail::Handler<void(uint16_t)>
```

Handler invoked when a QoS 1 or QoS 2 publish completes, given its packet id.

#### `SubackHandler`

```cpp
using mqtt::Client< Cfg >::SubackHandler = detail::Handler<void(uint16_t, etl::span<const uint8_t>)>
```

Handler invoked on SUBACK with the packet id and the broker's granted QoS for each requested filter.

#### `Client`

```cpp
mqtt::Client< Cfg >::Client(Transport &transport, Clock &clock) noexcept
```

Construct a client over a transport and a clock.

Both are borrowed, not owned, and must outlive the client. Construction performs no I/O and no allocation.

- *Parameter* `transport` — The byte stream to run MQTT over. See transport.hpp.
- *Parameter* `clock` — A monotonic millisecond source; it may wrap.

#### `~Client`

```cpp
mqtt::Client< Cfg >::~Client()=default
```

#### `on_message`

```cpp
void mqtt::Client< Cfg >::on_message(MessageHandler h) noexcept
```

Fallback handler for messages no per-subscription handler matched.

Dispatch is by filter match, not by "first match wins": a message that matches several subscriptions is delivered to each of their handlers, in table order  until one of them ends the session, after which the rest are not called. Subscribing to both "a/#" and "a/b" therefore sees "a/b" twice. This fallback runs only when no per-subscription handler matched at all.

#### `on_connect`

```cpp
void mqtt::Client< Cfg >::on_connect(ConnectHandler h) noexcept
```

Invoked once the broker accepts the CONNECT.

#### `on_disconnect`

```cpp
void mqtt::Client< Cfg >::on_disconnect(DisconnectHandler h) noexcept
```

Invoked whenever an established or attempted session ends, with the reason.

#### `on_delivery_complete`

```cpp
void mqtt::Client< Cfg >::on_delivery_complete(DeliveryHandler h) noexcept
```

Invoked when a QoS 1 or QoS 2 publish completes its handshake.

#### `on_suback`

```cpp
void mqtt::Client< Cfg >::on_suback(SubackHandler h) noexcept
```

Invoked on SUBACK with the broker's granted QoS per requested filter.

#### `connect`

```cpp
Error mqtt::Client< Cfg >::connect(const ConnectOptions &opts) noexcept
```

Begin connecting.

Non-blocking: the CONNECT packet is serialized immediately, so `opts` and everything it points at may be destroyed as soon as this returns. Progress happens in step().

#### `disconnect`

```cpp
Error mqtt::Client< Cfg >::disconnect() noexcept
```

Queue a DISCONNECT and close once it has gone out.

Graceful: the broker will not publish the will message.

#### `abort`

```cpp
void mqtt::Client< Cfg >::abort() noexcept
```

Drop the connection immediately without a DISCONNECT.

The broker will publish the will message, which is the point.

#### `publish`

```cpp
Error mqtt::Client< Cfg >::publish(etl::string_view topic, etl::span< const uint8_t > payload, QoS qos=QoS::AtMostOnce, bool retain=false, uint16_t *out_packet_id=nullptr) noexcept
```

Publish a message.

QoS 0 is serialized straight into the transmit queue. QoS 1 and 2 also take an inflight slot and keep a serialized copy for retransmission, so they fail with Error::NoInflightSlot when the window is full and Error::PayloadTooLarge when the packet exceeds max_persisted_msg_size.

- *Parameter* `out_packet_id` — Optional; receives the assigned id for QoS > 0.

#### `publish`

```cpp
Error mqtt::Client< Cfg >::publish(etl::string_view topic, etl::string_view payload, QoS qos=QoS::AtMostOnce, bool retain=false, uint16_t *out_packet_id=nullptr) noexcept
```

Convenience overload for text payloads.

#### `subscribe`

```cpp
Error mqtt::Client< Cfg >::subscribe(etl::string_view filter, QoS qos=QoS::AtMostOnce, MessageHandler handler=MessageHandler(), uint16_t *out_packet_id=nullptr) noexcept
```

Subscribe to one filter, optionally with a dedicated handler.

The filter is copied into the subscription table, so the caller's string need not outlive the call. The subscription is retained across reconnects and re-sent automatically.

#### `subscribe`

```cpp
Error mqtt::Client< Cfg >::subscribe(etl::span< const TopicSubscription > subs, MessageHandler handler=MessageHandler(), uint16_t *out_packet_id=nullptr) noexcept
```

Subscribe to several filters in one SUBSCRIBE packet.

All entries share `handler`; pass a default-constructed handler to route them to the on_message fallback instead.

#### `unsubscribe`

```cpp
Error mqtt::Client< Cfg >::unsubscribe(etl::string_view filter, uint16_t *out_packet_id=nullptr) noexcept
```

Unsubscribe from one filter. The table entry is removed on UNSUBACK.

#### `unsubscribe`

```cpp
Error mqtt::Client< Cfg >::unsubscribe(etl::span< const etl::string_view > filters, uint16_t *out_packet_id=nullptr) noexcept
```

#### `step`

```cpp
Error mqtt::Client< Cfg >::step() noexcept
```

Advance the client.

Call this regularly  at least several times per keep-alive interval. Never blocks.

The keep-alive is not a watchdog on the caller's loop. pump_rx() processes the PINGRESP before pump_keep_alive() looks at the clock, so a loop starved to one step() every 600 s against a 10 s keep-alive holds its session indefinitely as long as the broker answers. A starved loop is caught by the broker's 1.5x grace window, not here. Anything that must notice a late loop needs its own timer; ms_since_last_receive() is the value to hang one on.

Returns Error::Ok when everything is fine (including when there was simply nothing to do). Any other value means the session has just ended and the same value was passed to the on_disconnect handler  with one exception, Error::Reentrant, which means only that this call came from inside a handler and did nothing. The session is untouched and no handler was notified, so `if (step() != Error::Ok) reconnect();` would tear down a healthy connection; a handler that calls step() should check for that code, and an application that never does cannot receive it.

Refused from a handler, rather than forbidden there: the nested call returns Error::Reentrant and does nothing, and the session carries on. A handler runs inside step(), on the buffer step() is in the middle of draining, so a nested call would re-drain the same bytes, re-enter the same handler and recurse without bound  breaking the bounded-stack guarantee this library measures on target in CI. Not [[nodiscard]], deliberately, unlike connect(), publish(), subscribe() and unsubscribe(), which all carry it. A loop that calls step() and then asks is_connected() is a correct use, and it is the shape the examples take  so the attribute would report working code. The four calls that carry it are the ones whose returned Error is the only report of the failure: nothing else tells a caller that a publish was refused.

#### `state`

```cpp
State mqtt::Client< Cfg >::state() const noexcept
```

#### `is_connected`

```cpp
bool mqtt::Client< Cfg >::is_connected() const noexcept
```

#### `last_error`

```cpp
Error mqtt::Client< Cfg >::last_error() const noexcept
```

Reason the last session ended, or the CONNECT failure reason.

#### `connack`

```cpp
const ConnackInfo & mqtt::Client< Cfg >::connack() const noexcept
```

The broker's CONNACK, valid once on_connect has fired.

When last_error() is Error::ConnectionRefused, connack().code says why.

#### `inflight_count`

```cpp
size_t mqtt::Client< Cfg >::inflight_count() const noexcept
```

Outbound QoS > 0 messages currently awaiting acknowledgement.

#### `subscription_count`

```cpp
size_t mqtt::Client< Cfg >::subscription_count() const noexcept
```

#### `ms_since_last_receive`

```cpp
uint32_t mqtt::Client< Cfg >::ms_since_last_receive() const noexcept
```

Milliseconds since the transport last produced any bytes.

Useful as a liveness signal alongside the keep-alive machinery.

#### `inbound_overflow_count`

```cpp
uint32_t mqtt::Client< Cfg >::inbound_overflow_count() const noexcept
```

Count of inbound QoS 2 messages dropped because the tracking table was full.

At a non-zero max_inflight_in a rising value means the table is undersized for the broker's delivery rate. At max_inflight_in == 0 the table is never anything but full, so this rises once per inbound QoS 2 message and is the only signal that they are being discarded.

#### `tx_backpressure_count`

```cpp
uint32_t mqtt::Client< Cfg >::tx_backpressure_count() const noexcept
```

Count of acknowledgements deferred because the transmit queue was full.

The protocol recovers on its own  the peer retransmits and the ack is sent then  so this is a tuning signal rather than an error: a persistently rising value means tx_buffer_size is undersized for the traffic, or step() is not being called often enough to drain it.

#### `tx_pending`

```cpp
size_t mqtt::Client< Cfg >::tx_pending() const noexcept
```

Bytes serialized but not yet accepted by the transport.

Useful as a backpressure signal before publishing more.

## `mqtt::Clock`

A monotonic millisecond time source.

The value is free to wrap; the client only ever compares differences using unsigned arithmetic, so a 32-bit counter rolling over every 49.7 days is handled correctly and needs no special casing.

### Members

#### `Clock`

```cpp
mqtt::Clock::Clock()=default
```

#### `~Clock`

```cpp
virtual mqtt::Clock::~Clock()=default
```

#### `now_ms`

```cpp
virtual uint32_t mqtt::Clock::now_ms() const noexcept=0
```

Milliseconds since an arbitrary fixed origin. Must be monotonic.

## `mqtt::Result`

A minimal expected-like carrier.

Trivially copyable for trivial T, holds no dynamic storage, and never throws. Reading value() when !ok() is a programming error and returns the default-constructed value rather than terminating, so a mis-checked call degrades predictably.

### Members

#### `Result`

```cpp
constexpr mqtt::Result< T >::Result(T value) noexcept
```

#### `Result`

```cpp
constexpr mqtt::Result< T >::Result(Error e) noexcept
```

#### `ok`

```cpp
constexpr bool mqtt::Result< T >::ok() const noexcept
```

#### `operator bool`

```cpp
constexpr mqtt::Result< T >::operator bool() const noexcept
```

#### `error`

```cpp
constexpr Error mqtt::Result< T >::error() const noexcept
```

#### `value`

```cpp
constexpr T mqtt::Result< T >::value() const noexcept
```

#### `value_or`

```cpp
constexpr T mqtt::Result< T >::value_or(T fallback) const noexcept
```

## `mqtt::Transport`

A non-blocking, ordered, reliable byte stream.

Implementations must never block. Every method returns promptly, reporting Error::WouldBlock when it made no progress. The client is driven from Client::step(), so a blocking implementation would stall the caller's whole superloop.

TLS fits this interface without modification: do the TCP connect and the handshake inside connect(), returning Error::WouldBlock until the handshake completes. The MQTT layer neither knows nor cares whether the bytes are encrypted. See examples/ for a worked mbedTLS-shaped adapter.

### Members

#### `Transport`

```cpp
mqtt::Transport::Transport()=default
```

#### `~Transport`

```cpp
virtual mqtt::Transport::~Transport()=default
```

#### `connect`

```cpp
virtual Error mqtt::Transport::connect() noexcept=0
```

Begin, or continue, establishing the connection.

- *Returns* `Error::Ok` — Connected and ready for send/recv.
- *Returns* `Error::WouldBlock` — Still in progress; call again later.
- *Returns* `Error::TransportFailure` — Unrecoverable; the client will close.

#### `send`

```cpp
virtual Error mqtt::Transport::send(etl::span< const uint8_t > data, size_t &written) noexcept=0
```

Write up to `data.size()` bytes.

Partial writes are expected and normal.

- *Parameter* `written` — Set to the number of bytes accepted. Must be set to 0 on any non-Ok return.

- *Returns* `Error::Ok` — `written` bytes were accepted (may be 0).
- *Returns* `Error::WouldBlock` — No room right now; nothing was written.
- *Returns* `Error::TransportClosed` — Peer closed the connection.
- *Returns* `Error::TransportFailure` — Unrecoverable error.

#### `recv`

```cpp
virtual Error mqtt::Transport::recv(etl::span< uint8_t > buffer, size_t &read) noexcept=0
```

Read up to `buffer.size()` bytes.

- *Parameter* `read` — Set to the number of bytes produced. Must be set to 0 on any non-Ok return. Returning Ok with read == 0 is allowed and treated as "nothing available".

- *Returns* `Error::Ok` — `read` bytes are in `buffer`.
- *Returns* `Error::WouldBlock` — Nothing available right now.
- *Returns* `Error::TransportClosed` — Peer performed an orderly shutdown.
- *Returns* `Error::TransportFailure` — Unrecoverable error.

#### `close`

```cpp
virtual void mqtt::Transport::close() noexcept=0
```

Tear down the connection. Must be idempotent and must not fail.

#### `is_connected`

```cpp
virtual bool mqtt::Transport::is_connected() const noexcept=0
```

Whether the byte stream is currently usable.

## `mqtt::TxQueue`

### Members

#### `capacity`

```cpp
static constexpr size_t mqtt::TxQueue< Capacity >::capacity() noexcept
```

#### `pending`

```cpp
size_t mqtt::TxQueue< Capacity >::pending() const noexcept
```

Bytes written but not yet handed to the transport.

#### `empty`

```cpp
bool mqtt::TxQueue< Capacity >::empty() const noexcept
```

#### `reserve`

```cpp
bool mqtt::TxQueue< Capacity >::reserve(size_t n) noexcept
```

Make room for `n` contiguous bytes at the tail, compacting if that is what it takes.

Returns false if `n` cannot fit even after compaction.

#### `write_span`

```cpp
etl::span< uint8_t > mqtt::TxQueue< Capacity >::write_span() noexcept
```

Writable region at the tail. Call reserve() first.

#### `commit`

```cpp
void mqtt::TxQueue< Capacity >::commit(size_t n) noexcept
```

Publish `n` bytes previously written into write_span().

#### `peek`

```cpp
etl::span< const uint8_t > mqtt::TxQueue< Capacity >::peek() const noexcept
```

The bytes waiting to go out, as one contiguous span.

#### `consume`

```cpp
void mqtt::TxQueue< Capacity >::consume(size_t n) noexcept
```

Drop `n` bytes from the front after the transport accepted them.

#### `clear`

```cpp
void mqtt::TxQueue< Capacity >::clear() noexcept
```

## `mqtt::detail::Handler`

A callback slot: a delegate that refuses a temporary callable.

A delegate stores a pointer to the callable rather than owning it, so one bound to a callable that dies at the end of the statement is left pointing at nothing. ETL deletes construction from an rvalue callable for that reason, but its constraint exempts anything convertible to a plain function pointer  which a capture-less lambda is. That exemption reopens the hole for exactly the inline lambda a caller is most likely to write:

```cpp
client.on_message([](const mqtt::Message& m) { handle(m); });   // rejected

static auto handler = [](const mqtt::Message& m) { handle(m); };
client.on_message(handler);                                     // fine
```

Any lvalue the caller keeps alive binds as before  a static, a member, or a named local that outlives the client. Only the temporary is rejected, and at compile time rather than by dangling at run time.

Composition rather than derivation because etl::delegate is final. It holds one delegate and nothing else, so sizeof(Client<Cfg>) is unchanged.

### Members

#### `Delegate`

```cpp
using mqtt::detail::Handler< Sig >::Delegate = etl::delegate<Sig>
```

The underlying delegate.

Exposed because binding a member function goes through its create():

```cpp
using H = mqtt::Client<Cfg>::MessageHandler;
client.on_message(H::Delegate::create<Sensor, &Sensor::on_message>(sensor));
```

The object bound there must outlive the client, for the same reason a callable must.

#### `Handler`

```cpp
mqtt::detail::Handler< Sig >::Handler() noexcept=default
```

An unset slot. call_if() on one does nothing.

#### `Handler`

```cpp
mqtt::detail::Handler< Sig >::Handler(const Delegate &d) noexcept
```

Delegates built by Delegate::create() arrive as the delegate type.

#### `Handler`

```cpp
mqtt::detail::Handler< Sig >::Handler(F &f) noexcept
```

A named callable, whose lifetime the caller owns.

F deduces the const on a const lvalue, so this one template covers both.

#### `call_if`

```cpp
auto mqtt::detail::Handler< Sig >::call_if(A &&... a) const
```

Invoke if a callable is bound; do nothing if not.

#### `operator()`

```cpp
auto mqtt::detail::Handler< Sig >::operator()(A &&... a) const
```

Invoke unconditionally.

Undefined if nothing is bound, exactly as for the underlying delegate  check is_valid() first.

#### `is_valid`

```cpp
bool mqtt::detail::Handler< Sig >::is_valid() const noexcept
```

## `mqtt::Client::OutboundSlot`

One outbound QoS > 0 message.

`packet` holds whatever must be retransmitted right now: the PUBLISH before PUBREC arrives, then the much smaller PUBREL. Reusing the buffer keeps the footprint flat.

### Members

#### `packet`

```cpp
etl::array<uint8_t, kPersistSize> mqtt::Client< Cfg >::OutboundSlot::packet
```

#### `packet_id`

```cpp
uint16_t mqtt::Client< Cfg >::OutboundSlot::packet_id
```

#### `packet_len`

```cpp
uint16_t mqtt::Client< Cfg >::OutboundSlot::packet_len
```

#### `last_sent_ms`

```cpp
uint32_t mqtt::Client< Cfg >::OutboundSlot::last_sent_ms
```

#### `qos`

```cpp
QoS mqtt::Client< Cfg >::OutboundSlot::qos
```

#### `phase`

```cpp
Phase mqtt::Client< Cfg >::OutboundSlot::phase
```

## `mqtt::Client::PendingAck`

### Members

#### `subs`

```cpp
etl::vector<uint16_t, Cfg::max_topics_per_request> mqtt::Client< Cfg >::PendingAck::subs
```

sub_ids of the subscriptions this request covers, in wire order.

#### `sent_ms`

```cpp
uint32_t mqtt::Client< Cfg >::PendingAck::sent_ms
```

#### `packet_id`

```cpp
uint16_t mqtt::Client< Cfg >::PendingAck::packet_id
```

#### `expected`

```cpp
PacketType mqtt::Client< Cfg >::PendingAck::expected
```

## `mqtt::Client::Subscription`

### Members

#### `filter`

```cpp
etl::string<Cfg::max_topic_len> mqtt::Client< Cfg >::Subscription::filter
```

#### `handler`

```cpp
MessageHandler mqtt::Client< Cfg >::Subscription::handler
```

#### `sub_id`

```cpp
uint16_t mqtt::Client< Cfg >::Subscription::sub_id
```

Identity that survives table compaction.

A SUBACK that refuses a filter erases an entry and shifts every entry after it, so a position recorded when the request was sent is worthless by the time the ack arrives  including positions recorded by a *different* request that is still in flight. Acks therefore name subscriptions by id and look them up, never by index.

#### `requested_qos`

```cpp
QoS mqtt::Client< Cfg >::Subscription::requested_qos
```

#### `granted_qos`

```cpp
uint8_t mqtt::Client< Cfg >::Subscription::granted_qos
```

#### `needs_resub`

```cpp
bool mqtt::Client< Cfg >::Subscription::needs_resub
```

## `mqtt::ConfigCheck`

Compile-time sanity checks, instantiated by Client.

Failures here are configuration bugs and are caught at build time rather than at 3am.

## `mqtt::ConnackInfo`

Result of a completed CONNECT handshake.

### Members

#### `code`

```cpp
ConnackCode mqtt::ConnackInfo::code
```

#### `session_present`

```cpp
bool mqtt::ConnackInfo::session_present
```

## `mqtt::ConnectOptions`

Parameters for the CONNECT packet.

The views need only stay valid for the duration of the Client::connect() call: the CONNECT packet is serialized into the transmit queue immediately, so nothing is retained afterwards. Stack-allocated options are fine.

### Members

#### `client_id`

```cpp
etl::string_view mqtt::ConnectOptions::client_id
```

#### `username`

```cpp
etl::string_view mqtt::ConnectOptions::username
```

empty = omit

#### `password`

```cpp
etl::span<const uint8_t> mqtt::ConnectOptions::password
```

empty = omit

#### `will`

```cpp
Will mqtt::ConnectOptions::will
```

default-constructed = omit

#### `keep_alive_s`

```cpp
uint16_t mqtt::ConnectOptions::keep_alive_s
```

#### `clean_session`

```cpp
bool mqtt::ConnectOptions::clean_session
```

## `mqtt::DefaultConfig`

Default capacities, tuned for a small sensor-class node.

Derive and override to resize. C++17 has no class-type non-type template parameters, so configuration is passed as a *type*:

```cpp
struct MyConfig : mqtt::DefaultConfig
{
    static constexpr size_t rx_buffer_size          = 2048;
    static constexpr size_t max_inflight_out        = 8;
    static constexpr size_t max_persisted_msg_size  = 256;
};
mqtt::Client<MyConfig> client{transport, clock};
```

### Members

#### `rx_buffer_size`

```cpp
constexpr size_t mqtt::DefaultConfig::rx_buffer_size
```

Receive assembly buffer.

Must hold the largest inbound packet whole, including its fixed header. Inbound packets larger than this are reported as Error::PacketTooLarge and drop the connection.

#### `tx_buffer_size`

```cpp
constexpr size_t mqtt::DefaultConfig::tx_buffer_size
```

Outgoing byte FIFO.

Holds serialized packets awaiting the transport. Must be at least as large as the biggest single packet you publish.

#### `max_topic_len`

```cpp
constexpr size_t mqtt::DefaultConfig::max_topic_len
```

Longest topic name or topic filter, in bytes (UTF-8, no NUL).

#### `max_client_id_len`

```cpp
constexpr size_t mqtt::DefaultConfig::max_client_id_len
```

Longest client identifier.

#### `max_username_len`

```cpp
constexpr size_t mqtt::DefaultConfig::max_username_len
```

Longest username; password is bounded by max_password_len.

#### `max_password_len`

```cpp
constexpr size_t mqtt::DefaultConfig::max_password_len
```

#### `max_inflight_out`

```cpp
constexpr size_t mqtt::DefaultConfig::max_inflight_out
```

Concurrent outbound QoS 1 / QoS 2 messages awaiting acknowledgement.

This is the MQTT "inflight window". Set to 0 to forbid QoS > 0 publishing entirely.

Zero means none for every capacity that accepts it, rather than the one slot the storage still holds. For the three that bound a call the application makes  this one, max_subscriptions and max_pending_acks  that call is refused. max_inflight_in bounds what the broker sends, so there is no call to refuse; see the note there.

The storage does not quite go away. A zero-length array is ill-formed, so every table still declares one element that nothing is ever put into.

That residue only costs anything here, because an outbound slot carries a max_persisted_msg_size buffer  so setting max_inflight_out to 0 on its own leaves one buffer of that size that nothing can reach. Set max_persisted_msg_size to 0 alongside it, which shrinks the remaining slot's buffer to a single byte. The worked sensor profile in docs/configuration.md sets both.

#### `max_persisted_msg_size`

```cpp
constexpr size_t mqtt::DefaultConfig::max_persisted_msg_size
```

Bytes reserved per outbound slot to hold the serialized PUBLISH so it can be retransmitted with DUP set.

Total cost is max_inflight_out * max_persisted_msg_size.

#### `max_inflight_in`

```cpp
constexpr size_t mqtt::DefaultConfig::max_inflight_in
```

Packet ids of inbound QoS 2 messages received but not yet released.

Used for duplicate suppression between PUBREC and PUBCOMP. Set to 0 to track none, which makes every inbound QoS 2 message an overflow: it is counted by inbound_overflow_count() and left for the broker to retransmit rather than being acknowledged.

Zero is worth setting only on a client that never subscribes above QoS 1, because it saves no memory: the one-element residue plus struct padding absorbs the difference, and sizeof(Client<Cfg>) is unchanged against the default of 4. What it does change is that inbound QoS 2 becomes permanently undeliverable instead of transiently blocked, and silently so  no call was made, so there is no error to return, and MQTT 3.1.1 has no way to refuse the QoS to the peer. inbound_overflow_count() is the only evidence.

#### `max_subscriptions`

```cpp
constexpr size_t mqtt::DefaultConfig::max_subscriptions
```

Active subscriptions retained for redelivery on reconnect and for per-subscription callback dispatch.

Set to 0 to refuse every subscribe() with Error::NoSubscriptionSlot.

#### `max_pending_acks`

```cpp
constexpr size_t mqtt::DefaultConfig::max_pending_acks
```

SUBSCRIBE / UNSUBSCRIBE requests awaiting their ack.

Set to 0 to refuse both with Error::NoPendingAckSlot  a client that only publishes needs neither.

#### `max_topics_per_request`

```cpp
constexpr size_t mqtt::DefaultConfig::max_topics_per_request
```

Topic filters permitted in a single SUBSCRIBE/UNSUBSCRIBE packet.

#### `retry_interval_ms`

```cpp
constexpr uint32_t mqtt::DefaultConfig::retry_interval_ms
```

Retransmit an unacknowledged QoS > 0 packet after this many milliseconds.

0 disables timed retransmission (retry only on reconnect).

#### `connect_timeout_ms`

```cpp
constexpr uint32_t mqtt::DefaultConfig::connect_timeout_ms
```

Give up on the CONNECT handshake after this long.

## `mqtt::FixedHeader`

The one-byte type/flags header plus the decoded remaining length.

Unlike Paho's bitfield union, this carries no endianness assumptions and no implementation-defined bitfield layout, so it behaves identically on every target and is safe to memcpy or store.

### Members

#### `type`

```cpp
PacketType mqtt::FixedHeader::type
```

#### `dup`

```cpp
bool mqtt::FixedHeader::dup
```

#### `qos`

```cpp
QoS mqtt::FixedHeader::qos
```

#### `retain`

```cpp
bool mqtt::FixedHeader::retain
```

#### `remaining_length`

```cpp
uint32_t mqtt::FixedHeader::remaining_length
```

#### `header_size`

```cpp
size_t mqtt::FixedHeader::header_size() const noexcept
```

Bytes the fixed header itself occupies on the wire.

#### `total_size`

```cpp
size_t mqtt::FixedHeader::total_size() const noexcept
```

Total wire size of the packet: fixed header plus remaining length.

#### `to_byte`

```cpp
uint8_t mqtt::FixedHeader::to_byte() const noexcept
```

The first byte as it appears on the wire.

#### `from_byte`

```cpp
static Result< FixedHeader > mqtt::FixedHeader::from_byte(uint8_t b) noexcept
```

Decode the first byte.

Validates the flag bits against the packet type, which catches a large class of malformed or misaligned streams early.

## `mqtt::Message`

A received message.

Topic and payload are *views into the receive buffer* and are only valid for the duration of the callback. Copy anything you need to keep  into your own storage, since we will not allocate for you.

### Members

#### `topic`

```cpp
etl::string_view mqtt::Message::topic
```

#### `payload`

```cpp
etl::span<const uint8_t> mqtt::Message::payload
```

#### `qos`

```cpp
QoS mqtt::Message::qos
```

#### `retain`

```cpp
bool mqtt::Message::retain
```

#### `dup`

```cpp
bool mqtt::Message::dup
```

#### `packet_id`

```cpp
uint16_t mqtt::Message::packet_id
```

## `mqtt::TopicSubscription`

One entry of a SUBSCRIBE request.

### Members

#### `filter`

```cpp
etl::string_view mqtt::TopicSubscription::filter
```

#### `qos`

```cpp
QoS mqtt::TopicSubscription::qos
```

## `mqtt::VbiDecode`

Decoded variable byte integer plus how many bytes it consumed.

### Members

#### `value`

```cpp
uint32_t mqtt::VbiDecode::value
```

#### `bytes`

```cpp
size_t mqtt::VbiDecode::bytes
```

## `mqtt::Will`

Last will and testament. Views must outlive the connect handshake.

### Members

#### `topic`

```cpp
etl::string_view mqtt::Will::topic
```

#### `payload`

```cpp
etl::span<const uint8_t> mqtt::Will::payload
```

#### `qos`

```cpp
QoS mqtt::Will::qos
```

#### `retain`

```cpp
bool mqtt::Will::retain
```

#### `valid`

```cpp
bool mqtt::Will::valid() const noexcept
```

## `mqtt::codec::PacketPeek`

Peek at the front of a receive buffer to work out how big the pending packet is, without consuming anything.

Returns Error::Incomplete while the fixed header is still arriving, which is the normal case on a stream transport and not a failure.

### Members

#### `header`

```cpp
FixedHeader mqtt::codec::PacketPeek::header
```

#### `header_bytes`

```cpp
size_t mqtt::codec::PacketPeek::header_bytes
```

size of the fixed header itself

#### `total_bytes`

```cpp
size_t mqtt::codec::PacketPeek::total_bytes
```

header_bytes + header.remaining_length

## `mqtt::codec::SubackView`

Decode SUBACK.

`return_codes` views into `body`; each entry is a granted QoS (0..2) or kSubackFailure (0x80).

### Members

#### `packet_id`

```cpp
uint16_t mqtt::codec::SubackView::packet_id
```

#### `return_codes`

```cpp
etl::span<const uint8_t> mqtt::codec::SubackView::return_codes
```

## Namespace `mqtt`

#### `ConnackCode`

CONNACK return codes (MQTT 3.1.1 section 3.2.2.3).

| Value | Meaning |
|---|---|
| `Accepted` | — |
| `UnacceptableProtocolVersion` | — |
| `IdentifierRejected` | — |
| `ServerUnavailable` | — |
| `BadUsernameOrPassword` | — |
| `NotAuthorized` | — |

#### `Error`

Every fallible operation in this library reports failure through this enum.

There are no exceptions and no error globals.

Fixed at one byte. There are 23 codes and room for two hundred more, and the narrower type packs better next to the other small members: it takes eight bytes off sizeof(Client<DefaultConfig>) on a 64-bit build for nothing.

The numeric values are spelled out because they are part of the public API rather than an accident of declaration order. Under the 1.x compatibility promise a code that is retired keeps its number and its slot, and the number is never reused for anything else. tests/test_error_values.cpp pins every one of them, so a change that would renumber the tail fails the suite instead of silently breaking a peer that stored the byte.

| Value | Meaning |
|---|---|
| `Ok` | — |
| `WouldBlock` | Operation incomplete; call again later. Never an error. |
| `Incomplete` | A partial packet was consumed; more bytes needed. |
| `InvalidArgument` | A parameter failed validation. |
| `NotConnected` | Operation requires an established MQTT session. |
| `AlreadyConnected` | connect() called while a session is active. |
| `NotSupported` | Feature intentionally omitted from this build. |
| `BufferTooSmall` | Serialization target ran out of room. |
| `TxQueueFull` | Outgoing byte queue cannot accept the packet right now. |
| `NoInflightSlot` | All QoS>0 outbound slots are occupied. |
| `NoSubscriptionSlot` | Subscription table is full. |
| `NoPendingAckSlot` | SUBSCRIBE/UNSUBSCRIBE ack tracking table is full. |
| `PayloadTooLarge` | Message exceeds the configured persisted-message size. |
| `TopicTooLong` | Topic or filter exceeds Config::max_topic_len. |
| `MalformedPacket` | Bytes on the wire did not parse. |
| `ProtocolViolation` | Peer did something the spec forbids. |
| `PacketTooLarge` | Inbound packet exceeds the receive buffer. |
| `ConnectionRefused` | Broker rejected CONNECT; see Client::connack(). |
| `KeepAliveTimeout` | No PINGRESP within the keep-alive window. |
| `ConnectTimeout` | Handshake did not finish within connect_timeout_ms. |
| `TransportFailure` | Underlying transport reported an unrecoverable error. |
| `TransportClosed` | Peer closed the connection. |
| `Reentrant` | step() was called from inside a handler. See Client::step(). |

#### `PacketType`

MQTT control packet types (MQTT 3.1.1 section 2.2.1).

| Value | Meaning |
|---|---|
| `Reserved` | — |
| `Connect` | — |
| `Connack` | — |
| `Publish` | — |
| `Puback` | — |
| `Pubrec` | — |
| `Pubrel` | — |
| `Pubcomp` | — |
| `Subscribe` | — |
| `Suback` | — |
| `Unsubscribe` | — |
| `Unsuback` | — |
| `Pingreq` | — |
| `Pingresp` | — |
| `Disconnect` | — |

#### `QoS`

Quality of service level.

| Value | Meaning |
|---|---|
| `AtMostOnce` | — |
| `AtLeastOnce` | — |
| `ExactlyOnce` | — |

#### `State`

Connection lifecycle.

| Value | Meaning |
|---|---|
| `Idle` | No connection and none being attempted. |
| `Connecting` | Waiting for Transport::connect() to complete. |
| `AwaitingConnack` | CONNECT sent, waiting for the broker's CONNACK. |
| `Connected` | Session established. |
| `Disconnecting` | DISCONNECT queued, draining the transmit queue. |

#### `elapsed_ms`

```cpp
constexpr uint32_t mqtt::elapsed_ms(uint32_t now, uint32_t since) noexcept
```

Wrap-safe elapsed time. Correct across a uint32_t rollover.

#### `is_retryable`

```cpp
constexpr bool mqtt::is_retryable(Error e) noexcept
```

True for codes that mean "nothing went wrong, just try again".

#### `is_valid_filter`

```cpp
bool mqtt::is_valid_filter(etl::string_view filter) noexcept
```

Is `filter` a well-formed subscription filter? Rejects '#' in a non-final position, and '+'/'#' that do not occupy a whole level (for example "sport+" or "sport/tennis#").

#### `is_valid_mqtt_string`

```cpp
bool mqtt::is_valid_mqtt_string(etl::string_view s) noexcept
```

Is `s` a well-formed MQTT UTF-8 encoded string?

The spec's requirements, and what each one rules out:

- 

**MQTT-1.5.3-1** — the data must be well-formed UTF-8 as defined by RFC 3629. That rejects truncated sequences, stray continuation bytes, the obsolete five- and six-byte forms, code points above U+10FFFF, and **overlong encodings** — a shorter value spelled in more bytes than it needs. Overlongs are the interesting one: they let the same string be written two ways, so a filter that inspects the bytes and a consumer that decodes them can disagree about what they are looking at.

- 

**MQTT-1.5.3-1** also forbids encoding the surrogate halves U+D800..U+DFFF, which are a UTF-16 mechanism and not characters.

- 

**MQTT-1.5.3-2** — the string must not contain U+0000. Legal UTF-8, illegal here, and worth catching before it reaches a caller who passes the pointer to something that stops at a NUL.

Deliberately *not* rejected:

- 

**U+FEFF**, the byte order mark. MQTT-1.5.3-3 says the data may contain it and that a receiver must not skip or strip it, so it is an ordinary character here.

- 

**Control characters** U+0001..U+001F and U+007F..U+009F. The spec says a well-behaved implementation *should not* include them, not that it must not, and rejecting on a SHOULD would drop traffic a conforming peer is entitled to send.

O(n), no allocation, no recursion, no table. Safe from a constrained stack.

#### `is_valid_topic_name`

```cpp
bool mqtt::is_valid_topic_name(etl::string_view name) noexcept
```

Is `name` a well-formed topic *name* for publishing? Topic names must be non-empty and must contain no wildcard characters.

#### `to_string`

```cpp
const char * mqtt::to_string(State s) noexcept
```

#### `to_string`

```cpp
const char * mqtt::to_string(Error e) noexcept
```

Human-readable name for an error, for logging.

Returns a static string; never allocates.

#### `to_string`

```cpp
const char * mqtt::to_string(PacketType t) noexcept
```

#### `to_string`

```cpp
const char * mqtt::to_string(ConnackCode c) noexcept
```

#### `topic_matches`

```cpp
bool mqtt::topic_matches(etl::string_view filter, etl::string_view topic) noexcept
```

Does `topic` match subscription `filter`?

Implements the full wildcard rules: '+' matches exactly one level, '#' matches the current level and everything below it and may only appear as the final level. Topics beginning with '$' are not matched by a filter that starts with a wildcard, as the spec requires.

Runs in O(len) with no allocation and no recursion, so it is safe to call from a constrained stack.

#### `vbi_decode`

```cpp
Result< VbiDecode > mqtt::vbi_decode(etl::span< const uint8_t > in) noexcept
```

Decode a variable byte integer from the front of `in`.

Returns Error::Incomplete if `in` holds a valid but unterminated prefix, and Error::MalformedPacket if the encoding is invalid (more than four bytes).

#### `vbi_encode`

```cpp
Result< size_t > mqtt::vbi_encode(etl::span< uint8_t > out, uint32_t value) noexcept
```

Encode `value` into `out`.

Returns the number of bytes written, or Error::BufferTooSmall / Error::InvalidArgument.

#### `vbi_size`

```cpp
size_t mqtt::vbi_size(uint32_t value) noexcept
```

Number of bytes the variable byte integer encoding of `value` occupies.

Returns 0 if the value is out of range.

## Namespace `mqtt::codec`

#### `connect_remaining_length`

```cpp
Result< uint32_t > mqtt::codec::connect_remaining_length(const ConnectOptions &opts) noexcept
```

Remaining length of the CONNECT packet these options produce.

#### `decode_connack`

```cpp
Result< ConnackInfo > mqtt::codec::decode_connack(etl::span< const uint8_t > body) noexcept
```

Decode CONNACK. `body` is the remaining-length region, fixed header removed.

#### `decode_packet_id`

```cpp
Result< uint16_t > mqtt::codec::decode_packet_id(etl::span< const uint8_t > body) noexcept
```

Decode PUBACK / PUBREC / PUBREL / PUBCOMP / UNSUBACK: a bare packet id.

#### `decode_publish`

```cpp
Result< Message > mqtt::codec::decode_publish(const FixedHeader &header, etl::span< const uint8_t > body) noexcept
```

Decode PUBLISH. Topic and payload in the result view into `body`.

#### `decode_suback`

```cpp
Result< SubackView > mqtt::codec::decode_suback(etl::span< const uint8_t > body) noexcept
```

#### `encode_ack`

```cpp
Result< size_t > mqtt::codec::encode_ack(etl::span< uint8_t > out, PacketType type, uint16_t packet_id) noexcept
```

PUBACK, PUBREC, PUBREL or PUBCOMP  all share the same two-byte body.

#### `encode_connect`

```cpp
Result< size_t > mqtt::codec::encode_connect(etl::span< uint8_t > out, const ConnectOptions &opts) noexcept
```

#### `encode_empty`

```cpp
Result< size_t > mqtt::codec::encode_empty(etl::span< uint8_t > out, PacketType type) noexcept
```

PINGREQ or DISCONNECT  header only, no body.

#### `encode_publish`

```cpp
Result< size_t > mqtt::codec::encode_publish(etl::span< uint8_t > out, etl::string_view topic, etl::span< const uint8_t > payload, QoS qos, bool retain, bool dup, uint16_t packet_id) noexcept
```

#### `encode_subscribe`

```cpp
Result< size_t > mqtt::codec::encode_subscribe(etl::span< uint8_t > out, uint16_t packet_id, etl::span< const TopicSubscription > subs) noexcept
```

#### `encode_unsubscribe`

```cpp
Result< size_t > mqtt::codec::encode_unsubscribe(etl::span< uint8_t > out, uint16_t packet_id, etl::span< const etl::string_view > filters) noexcept
```

#### `peek_header`

```cpp
Result< PacketPeek > mqtt::codec::peek_header(etl::span< const uint8_t > in) noexcept
```

#### `publish_remaining_length`

```cpp
Result< uint32_t > mqtt::codec::publish_remaining_length(etl::string_view topic, size_t payload_len, QoS qos) noexcept
```

Remaining length of a PUBLISH with this topic, payload and QoS.

#### `read_string`

```cpp
Result< etl::string_view > mqtt::codec::read_string(etl::byte_stream_reader &r) noexcept
```

Read a length-prefixed UTF-8 string as a view into the stream's buffer.

#### `subscribe_remaining_length`

```cpp
Result< uint32_t > mqtt::codec::subscribe_remaining_length(etl::span< const TopicSubscription > subs) noexcept
```

Remaining length of a SUBSCRIBE covering these subscriptions.

#### `unsubscribe_remaining_length`

```cpp
Result< uint32_t > mqtt::codec::unsubscribe_remaining_length(etl::span< const etl::string_view > filters) noexcept
```

Remaining length of an UNSUBSCRIBE covering these filters.

#### `utf8_size`

```cpp
constexpr size_t mqtt::codec::utf8_size(size_t len) noexcept
```

Wire size of a length-prefixed UTF-8 string: two length bytes plus the data.

#### `write_binary`

```cpp
Error mqtt::codec::write_binary(etl::byte_stream_writer &w, etl::span< const uint8_t > d) noexcept
```

Write length-prefixed binary data (same wire format, different intent).

#### `write_string`

```cpp
Error mqtt::codec::write_string(etl::byte_stream_writer &w, etl::string_view s) noexcept
```

Write a length-prefixed UTF-8 string.

