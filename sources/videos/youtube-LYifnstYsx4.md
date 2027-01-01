# Diagnosis + Understanding EVAP Systems (SBQM Full Video)

[Watch on YouTube](https://www.youtube.com/watch?v=LYifnstYsx4) · Schrodingers Box · 18:22
[EVAP leak · 1](../playlists/youtube-PLsL28no_u_qQvCgxKmKAV_ePgJonY7mks.md)

**Transcript reviewed** · [Video text source](https://youtu.be/LYifnstYsx4) · 2026-12-16
Timing and images unverified.

## Individual-pass summary

A Buick Century stalls at idle without a warning light. The presenter says he found a rich condition in the field and suspects EVAP. The actual lesson is a diagram of a GM-style system. Fuel vapor reaches the canister, the vent normally communicates with atmosphere, and the purge valve controls the path to intake vacuum. The pressure sensor he means is on the tank, distinct from fuel rail pressure.

## Diagnostic trace

In the vacuum example the controller closes the vent, admits intake vacuum through purge, then closes purge. Failure to develop vacuum, loss of vacuum after isolation and failure to return toward atmospheric pressure when vented are different faults. In the pump example the pressure changes in the other direction. Identify the fitted monitor before interpreting the trace.

## Transferable lessons

A8. Smoke leaving a vent that was never closed is expected in his example. Confirm the commanded state, actual valve response and which volume the pressure sensor sees before estimating leak size. A rich idle also requires evidence of intake vapor flow at the wrong time.

## Verification notes

The text is inconsistent about the electrical state of the purge coil. Use vehicle-specific logic. No actual Buick test sequence or final cause appears here, even though the closing remarks say the car was subsequently fixed.

[Source](https://youtu.be/LYifnstYsx4). Individual text pass only. Visuals and timing unverified.

## Source metadata

```json
{
  "source_kind": "video",
  "platform": "youtube",
  "video_id": "LYifnstYsx4",
  "url": "https://www.youtube.com/watch?v=LYifnstYsx4",
  "title": "Diagnosis + Understanding EVAP Systems (SBQM Full Video)",
  "channel": "Schrodingers Box",
  "duration": "18:22",
  "coverage": [
    "evap"
  ],
  "title_based_topic_hints": [],
  "relevance_status": "active",
  "review_status": "transcript-reviewed",
  "review_basis": "YouTube text for this video ID · entire available text read · images and timed completeness unverified",
  "reviewed_at": "2026-12-16",
  "playlist_memberships": [
    {
      "playlist_id": "PLsL28no_u_qQvCgxKmKAV_ePgJonY7mks",
      "playlist_title": "EVAP leak",
      "positions": [
        1
      ]
    }
  ],
  "metadata_provenance": {
    "kind": "playlist",
    "repository": "the-twin-pines/ASE",
    "commit": "2a77f8de864f3f8905c59a50d3e28690fe27e10d",
    "path": "sources/evap/playlist.md"
  },
  "text_source": {
    "url": "https://youtu.be/LYifnstYsx4",
    "caption_sha256": "47b093726e4467cdbfcc9c74bf5abe9437c9a30b5a2a22b322d9b57a4fa9270b",
    "caption_characters": 15794,
    "language": "en",
    "pass_state": "full-acquired-text-reviewed"
  }
}
```
