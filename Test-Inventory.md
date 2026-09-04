# Test inventory

Generated from `tests/` on every push, so this cannot drift from what actually runs.

**Last CI run:** 174 tests, 1246 checks, 0 failed checks in 0 tests

**174 tests across 14 suites.**

| Suite | Tests | Covers |
|---|---|---|
| `test_callback_reentrancy.cpp` | 9 |  |
| `test_client.cpp` | 59 | Handshakes, all three QoS flows, keep-alive, fragmentation, back-pressure and teardown. |
| `test_codec.cpp` | 33 | Encode/decode round trips, golden byte sequences, and malformed input. |
| `test_config_profiles.cpp` | 8 |  |
| `test_encode_bounds.cpp` | 2 |  |
| `test_error_values.cpp` | 3 |  |
| `test_no_alloc.cpp` | 4 | Global `operator new` replaced with a counter, then a full session driven through it. |
| `test_packet.cpp` | 11 | Variable byte integers against the spec's boundary table, and fixed-header flag validation. |
| `test_step_bounds.cpp` | 4 |  |
| `test_to_string.cpp` | 5 |  |
| `test_topic.cpp` | 9 | Wildcard matching, using the examples from MQTT 3.1.1 section 4.7 verbatim. |
| `test_tx_queue.cpp` | 9 |  |
| `test_utf8.cpp` | 10 |  |
| `test_wraparound.cpp` | 8 | The 16-bit packet id wrapping 65535 to 1, and the 32-bit millisecond clock crossing 2^32. |


## Why a hand-rolled harness

The library is compiled `-fno-exceptions`. A framework that reports
failures by throwing would quietly undermine the property under test,
so `tests/test_harness.hpp` is about 100 lines with a fixed-size
registration table that never allocates.

## The load-bearing suite

`test_no_alloc.cpp` is the one that matters. It replaces global
`operator new` with a counting version, arms it, and drives a full
session — connect, subscribe, publish at all three QoS levels,
inbound traffic, keep-alive, retransmission, table exhaustion, a
malformed-packet teardown and disconnect — then asserts the counter
is still zero. A second case proves construction does not allocate
either, so a `Client` can live in `.bss` on a target with no heap
linked at all.

## Beyond the unit tests

CI also runs the suite under AddressSanitizer and
UndefinedBehaviorSanitizer, and stands up a real Mosquitto broker to
exercise QoS 0/1/2 in both directions, failing the build if the
broker logs a protocol error. Unit tests can agree with a
misreading of the specification; a real broker will not.

## Full test list


<details><summary><code>test_callback_reentrancy.cpp</code></summary>

- `handler_may_abort_from_on_message`
- `handler_may_abort_from_on_connect`
- `handler_may_abort_from_on_suback`
- `handler_may_abort_from_on_delivery_complete`
- `handler_may_disconnect_from_on_message`
- `step_from_a_handler_is_refused_rather_than_recursing`
- `a_second_packet_after_an_aborting_handler_is_discarded`
- `a_handler_that_reconnects_does_not_write_to_the_closed_transport`
- `dispatch_stops_once_a_handler_has_ended_the_session`

</details>

<details><summary><code>test_client.cpp</code></summary>

- `client_completes_connect_handshake`
- `client_waits_for_slow_transport_connect`
- `client_reports_refused_connection`
- `client_times_out_a_stalled_handshake`
- `client_rejects_anonymous_id_on_a_resumable_session`
- `client_rejects_second_connect_while_active`
- `client_rejects_oversized_client_id`
- `client_publishes_qos0_without_taking_a_slot`
- `client_completes_qos1_handshake`
- `client_completes_qos2_handshake`
- `client_resends_pubrel_on_a_repeated_pubrec`
- `client_resubscribing_an_existing_filter_updates_it_in_place`
- `client_reports_full_inflight_window`
- `client_rejects_payload_larger_than_persisted_slot`
- `client_rejects_publish_when_not_connected`
- `client_rejects_wildcards_in_publish_topic`
- `client_retransmits_unacked_publish_with_dup`
- `client_delivers_qos0_message`
- `client_acks_inbound_qos1`
- `client_deduplicates_inbound_qos2`
- `client_holds_back_qos2_when_tracking_table_is_full`
- `client_subscribes_and_routes_to_handler`
- `client_drops_subscription_the_broker_refused`
- `client_unsubscribes_on_unsuback`
- `client_survives_a_refusal_that_compacts_the_table`
- `client_unsubscribes_regardless_of_argument_order`
- `client_rejects_invalid_filter`
- `client_reports_full_subscription_table`
- `client_resubscribes_when_broker_lost_the_session`
- `client_resubscribes_after_a_clean_session_reconnect`
- `client_rejects_credentials_longer_than_the_config`
- `client_rejects_a_will_topic_that_is_not_a_topic_name`
- `client_rejects_a_publish_topic_longer_than_the_config`
- `client_rejects_more_filters_than_one_packet_may_carry`
- `client_refuses_to_subscribe_or_unsubscribe_while_disconnected`
- `client_reports_a_full_pending_ack_table`
- `client_unsubscribes_a_filter_it_never_held`
- `client_disconnect_and_step_are_safe_when_idle`
- `client_disconnect_before_connack_closes_without_a_disconnect_packet`
- `client_keep_alive_of_zero_disables_pinging`
- `client_rejects_a_pingresp_with_a_body`
- `client_rejects_a_second_connack`
- `client_rejects_a_publish_before_the_session_is_up`
- `client_tolerates_acks_for_ids_it_is_not_tracking`
- `client_rejects_a_suback_that_answers_the_wrong_number_of_filters`
- `client_pings_before_the_keep_alive_expires`
- `client_drops_connection_when_pingresp_never_arrives`
- `client_survives_byte_at_a_time_transport`
- `client_holds_data_while_transport_refuses_writes`
- `client_defers_acks_instead_of_dropping_the_session`
- `client_reports_transport_close`
- `client_rejects_malformed_inbound_packet`
- `client_rejects_packet_larger_than_receive_buffer`
- `client_rejects_packets_a_server_must_not_send`
- `client_handles_several_packets_in_one_read`
- `client_sends_disconnect_then_closes`
- `client_abort_skips_the_disconnect_packet`
- `client_keeps_inflight_across_a_non_clean_reconnect`
- `client_discards_inflight_on_a_clean_reconnect`

</details>

<details><summary><code>test_codec.cpp</code></summary>

- `codec_connect_matches_golden_bytes`
- `codec_connect_sets_will_and_credential_flags`
- `codec_connect_rejects_password_without_username`
- `codec_connect_reports_buffer_too_small`
- `codec_publish_qos0_roundtrips`
- `codec_publish_qos2_carries_packet_id`
- `codec_publish_rejects_qos_without_packet_id`
- `codec_publish_decode_rejects_empty_topic`
- `codec_publish_decode_rejects_truncated_topic`
- `codec_publish_decode_rejects_dup_on_qos0`
- `codec_acks_roundtrip`
- `codec_ack_rejects_zero_packet_id`
- `codec_subscribe_encodes_filters_and_qos`
- `codec_subscribe_rejects_empty_list`
- `codec_unsubscribe_encodes_filters`
- `codec_connack_decodes`
- `codec_connack_rejects_reserved_bits_and_bad_code`
- `codec_suback_decodes_return_codes`
- `codec_suback_rejects_invalid_return_code`
- `codec_empty_packets`
- `codec_peek_reports_incomplete_until_header_arrives`
- `codec_publish_rejects_dup_on_qos0`
- `codec_rejects_qos_outside_the_defined_range`
- `codec_connack_rejects_session_present_with_a_refusal`
- `codec_connect_rejects_fields_that_cannot_be_length_prefixed`
- `codec_publish_rejects_an_unusable_topic`
- `codec_subscribe_rejects_an_unusable_filter`
- `codec_unsubscribe_rejects_an_empty_list_or_filter`
- `codec_requires_a_packet_id_where_the_wire_format_has_one`
- `codec_encode_ack_rejects_a_type_that_is_not_an_ack`
- `codec_peek_reports_incomplete_on_an_empty_buffer`
- `codec_decode_rejects_undersized_bodies`
- `codec_string_helpers_roundtrip`

</details>

<details><summary><code>test_config_profiles.cpp</code></summary>

- `config_with_no_inflight_window_refuses_qos_above_zero`
- `config_with_a_tiny_transmit_queue_reports_it_rather_than_overrunning`
- `config_with_a_packet_larger_than_the_queue_reports_buffer_too_small`
- `config_with_a_tiny_receive_buffer_ends_the_session_on_an_oversized_packet`
- `config_with_retransmission_disabled_holds_until_the_reconnect`
- `config_with_single_slot_tables_still_completes_a_session`
- `config_with_one_inbound_slot_holds_back_a_second_qos2_message`
- `a_capacity_configured_to_zero_means_none`

</details>

<details><summary><code>test_encode_bounds.cpp</code></summary>

- `encoders_never_write_past_the_buffer_they_are_given`
- `encoders_handle_a_two_byte_remaining_length_at_every_size`

</details>

<details><summary><code>test_error_values.cpp</code></summary>

- `error_values_are_pinned`
- `error_names_match_the_pinned_table`
- `error_table_covers_the_whole_enumeration`

</details>

<details><summary><code>test_no_alloc.cpp</code></summary>

- `zero_allocations_during_a_full_session`
- `zero_allocations_during_construction`
- `zero_allocations_under_error_and_exhaustion_paths`
- `client_footprint_is_a_pure_function_of_config`

</details>

<details><summary><code>test_packet.cpp</code></summary>

- `vbi_encodes_spec_boundaries`
- `vbi_decodes_spec_boundaries`
- `vbi_rejects_out_of_range_value`
- `vbi_encode_reports_small_buffer`
- `vbi_decode_reports_incomplete_prefix`
- `vbi_decode_rejects_five_byte_encoding`
- `vbi_decode_rejects_non_minimal_encoding`
- `fixed_header_roundtrips_publish_flags`
- `fixed_header_enforces_mandated_flag_bits`
- `fixed_header_rejects_reserved_and_bad_qos`
- `fixed_header_sizes_account_for_vbi`

</details>

<details><summary><code>test_step_bounds.cpp</code></summary>

- `step_does_a_bounded_amount_of_work_per_call`
- `the_work_per_step_does_not_grow_with_what_the_peer_has_queued`
- `a_flooded_client_still_makes_progress_across_steps`
- `a_receive_buffer_packed_with_packets_drains_in_one_step`

</details>

<details><summary><code>test_to_string.cpp</code></summary>

- `to_string_names_every_packet_type`
- `to_string_names_every_connack_code`
- `to_string_names_every_error`
- `to_string_names_every_state`
- `is_retryable_covers_only_the_flow_control_codes`

</details>

<details><summary><code>test_topic.cpp</code></summary>

- `topic_exact_matches`
- `topic_multilevel_wildcard`
- `topic_singlelevel_wildcard`
- `topic_dollar_topics_are_shielded_from_wildcards`
- `topic_filter_validation`
- `topic_name_validation`
- `topic_empty_levels_are_significant`
- `a_filter_ending_in_a_separator_matches_its_own_topic`
- `topic_matches_agrees_with_a_reference_over_every_short_pair`

</details>

<details><summary><code>test_tx_queue.cpp</code></summary>

- `tx_queue_starts_empty`
- `tx_queue_round_trips_bytes_in_order`
- `tx_queue_refuses_more_than_capacity`
- `tx_queue_reports_full_when_it_is`
- `tx_queue_compacts_to_make_room_and_keeps_the_unsent_bytes`
- `tx_queue_compaction_cannot_conjure_space`
- `tx_queue_resets_to_the_front_once_drained`
- `tx_queue_clamps_oversized_commit_and_consume`
- `tx_queue_clear_discards_everything`

</details>

<details><summary><code>test_utf8.cpp</code></summary>

- `utf8_accepts_well_formed_sequences`
- `utf8_accepts_what_the_spec_only_discourages`
- `utf8_rejects_the_null_character`
- `utf8_rejects_overlong_encodings`
- `utf8_rejects_surrogates_and_out_of_range_code_points`
- `utf8_rejects_structurally_malformed_sequences`
- `topic_validation_rejects_malformed_utf8`
- `encoder_refuses_to_emit_a_malformed_string`
- `a_publish_with_a_malformed_topic_ends_the_session`
- `a_publish_with_a_well_formed_multibyte_topic_is_delivered`

</details>

<details><summary><code>test_wraparound.cpp</code></summary>

- `packet_ids_never_use_zero_and_wrap_from_65535_to_one`
- `an_id_still_in_flight_is_not_reissued_across_the_wrap`
- `a_qos2_handshake_straddling_the_wrap_completes`
- `keep_alive_pings_once_across_the_clock_wrap`
- `keep_alive_still_times_out_across_the_clock_wrap`
- `retransmission_fires_once_across_the_clock_wrap`
- `connect_timeout_measures_correctly_across_the_clock_wrap`
- `ms_since_last_receive_stays_small_across_the_clock_wrap`

</details>
