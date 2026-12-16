# Explained! CAN BUS Diagnosis – How to Troubleshoot Faults.

[Watch on YouTube](https://www.youtube.com/watch?v=fZMNzKpCGfc) · ECU TESTING · 11:49
[Engine sensors and communication · 4](../playlists/youtube-local-sensors.md)

**Transcript reviewed** · [Video text source](https://youtu.be/fZMNzKpCGfc) · 2026-12-16
Timing and images unverified.

## Individual-pass summary

The presenter records which controllers answer before changing connections and explicitly uses a high-speed CAN example without a gateway. The 4:56 chapter considers the two end terminations visible from the diagnostic connector. At 5:54 he explains how a break in a branch to one module can leave both terminations visible. The 9:01 chapter returns to shorts.

## Diagnostic trace

If only one module is missing while both end resistors appear reachable, follow that module's branch on the diagram. An open spur can isolate the node without changing the path between the bus ends. Also verify the missing module's wake conditions, supply, grounds and connector contact. If several disappear together, locate the first shared junction.

## Transferable lessons

A6. Before splitting a network, predict which terminations and nodes will remain visible from the measurement point. A change expected from removing a terminator cannot identify a failed module. Restored traffic narrows the suspect area to what changed, including the connector.

## Verification notes

Publisher chapter times. A zero differential reading alone does not establish that the network is asleep or de-energized. Resistance checks require the vehicle's specified isolated condition. A gateway can hide an entire segment. No measured repair or binding pin assignments.

[Source](https://youtu.be/fZMNzKpCGfc). Individual text pass only. Visuals and timing unverified.

## Source metadata

```json
{
  "source_kind": "video",
  "platform": "youtube",
  "video_id": "fZMNzKpCGfc",
  "url": "https://www.youtube.com/watch?v=fZMNzKpCGfc",
  "title": "Explained! CAN BUS Diagnosis – How to Troubleshoot Faults.",
  "channel": "ECU TESTING",
  "duration": "11:49",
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
        4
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
    "url": "https://youtu.be/fZMNzKpCGfc",
    "caption_sha256": "83b5007fbe681814a0996e8f7d6302ae17cc0219324a76e0c7b7019dd0b758a6",
    "caption_characters": 11850,
    "language": "en",
    "pass_state": "full-acquired-text-reviewed"
  }
}
```
