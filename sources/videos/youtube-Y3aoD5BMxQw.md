# How To Diagnose A Faulty ECU With No Communication

[Watch on YouTube](https://www.youtube.com/watch?v=Y3aoD5BMxQw) · ECU TESTING · 6:50
[Engine sensors and communication · 2](../playlists/youtube-local-sensors.md)

**Transcript reviewed** · [Video text source](https://youtu.be/Y3aoD5BMxQw) · 2026-12-16
Timing and images unverified.

## Individual-pass summary

Tim reconstructs how an engine computer leaves standby. He checks connector seating, battery condition, grounds and permanent fused power. The ignition feed wakes the controller in his example. It then supplies a ground to the main relay coil. The switched contacts feed the controller again and supply other loads. Only then does he turn to network activity.

## Diagnostic trace

A silent controller with permanent battery voltage may still lack its switched feed. A coil command with no return of power through the contacts shifts attention to the relay supply, contacts, output fuses and wiring. A sag shared with actuators also raises the possibility of excessive demand on the branch. Compare the battery, feed and return under the same load.

## Transferable lessons

A6/A8. A circuit can pass a continuity check yet lose voltage when current flows. Likewise activity on the shared bus establishes that something is transmitting. Identify whether this controller actually responds before treating the network as healthy.

## Verification notes

The wake sequence and ground switching are examples. Verify all required feeds and network topology on the vehicle diagram. The presenter sells module testing. No actual failed ECU, service pinout or replacement result is established.

[Source](https://youtu.be/Y3aoD5BMxQw). Individual text pass only. Visuals and timing unverified.

## Source metadata

```json
{
  "source_kind": "video",
  "platform": "youtube",
  "video_id": "Y3aoD5BMxQw",
  "url": "https://www.youtube.com/watch?v=Y3aoD5BMxQw",
  "title": "How To Diagnose A Faulty ECU With No Communication",
  "channel": "ECU TESTING",
  "duration": "6:50",
  "coverage": [
    "engine-sensors"
  ],
  "title_based_topic_hints": [],
  "relevance_status": "active",
  "review_status": "transcript-reviewed",
  "review_basis": "YouTube text for this video ID · entire available text read · images and timed completeness unverified",
  "reviewed_at": "2026-12-16",
  "playlist_memberships": [
    {
      "playlist_id": "local-sensors",
      "playlist_title": "Engine sensors and communication",
      "positions": [
        2
      ]
    }
  ],
  "metadata_provenance": {
    "kind": "local-collection",
    "repository": "the-twin-pines/ASE",
    "commit": "d69208c8af0d5ff9b81b10fa78aee28e51e944ad",
    "path": "sources/urls.txt"
  },
  "text_source": {
    "url": "https://youtu.be/Y3aoD5BMxQw",
    "caption_sha256": "e34813b18b823765cef3f5a49b8df7237e8b3bbbf68fa93ce31206c6df02bf21",
    "caption_characters": 6417,
    "language": "en",
    "pass_state": "full-acquired-text-reviewed"
  }
}
```
