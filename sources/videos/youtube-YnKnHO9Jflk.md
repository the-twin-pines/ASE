# Bad throttle position sensor symptoms – P0121 P0122

[Watch on YouTube](https://www.youtube.com/watch?v=YnKnHO9Jflk) · ECU TESTING · 14:16
[Engine sensors and communication · 5](../playlists/youtube-local-sensors.md)

**Transcript reviewed** · [Video text source](https://youtu.be/YnKnHO9Jflk) · 2026-12-16
Timing and images unverified.

## Individual-pass summary

Tim distinguishes cable and motor-driven throttles, then follows a dual potentiometer with shared reference and return. On his example the two signals move oppositely. He compares a plate that sticks where carbon accumulates, a plate that oscillates, and voltage dropouts during an otherwise gradual sweep.

## Diagnostic trace

Compare requested angle, permitted motion and both feedback traces at the same instant. If both traces track the same limited travel coherently, investigate why travel was limited, including controller protection. If only one track drops out as the harness moves, follow its terminal and signal path. If both shift together, check their common circuits.

## Transferable lessons

A8/A6. Pedal position and throttle plate position are distinct on an electronic throttle. The controller can deliberately limit travel after detecting disagreement. Cleaning may change the learned idle position without resolving a circuit fault.

## Verification notes

No demonstrated repair. Opposite slopes, constant voltage sum and open-connector bias vary by design. A bias voltage expected earlier in this example also makes a blanket claim that any isolated ECU-pin voltage means failure untenable. No live manual plate manipulation or universal relearn method.

[Source](https://youtu.be/YnKnHO9Jflk). Individual text pass only. Visuals and timing unverified.

## Source metadata

```json
{
  "source_kind": "video",
  "platform": "youtube",
  "video_id": "YnKnHO9Jflk",
  "url": "https://www.youtube.com/watch?v=YnKnHO9Jflk",
  "title": "Bad throttle position sensor symptoms – P0121 P0122",
  "channel": "ECU TESTING",
  "duration": "14:16",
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
        5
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
    "url": "https://youtu.be/YnKnHO9Jflk",
    "caption_sha256": "d3a0b47ad19ef545c771c40113dc3400dbb695508aeaa4ffe8b46597dd709682",
    "caption_characters": 14562,
    "language": "en",
    "pass_state": "full-acquired-text-reviewed"
  }
}
```
