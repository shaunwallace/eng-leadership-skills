# Test: Voluntary Departure Announcement

## Scenario

Write a departure announcement for a well-liked engineer who made
significant contributions. Tests whether the skill produces something
specific and genuine rather than generic.

## Sample Input

```
I need to write a departure announcement for Priya, a Senior Backend
Engineer on my team. Her last day is April 18th.

Specific contributions:
- Built our real-time event processing pipeline from scratch. It now
  handles 2M events/day and has had 99.99% uptime since launch.
- Ran our first-ever internal tech talks series — organised 12 sessions
  over 6 months, which became one of the most popular Slack channels.
- Was the go-to person for debugging production incidents. Had a
  reputation for being calm under pressure and teaching others how
  to investigate systematically.
- Mentored three junior engineers, two of whom have since been promoted.

Audience: Engineering department (~50 people)
Channel: Slack
```

## Expected Output Characteristics

1. **Opens with the news immediately.** First sentence should state
   that Priya is leaving and when her last day is. No preamble.

2. **Contributions are specific to Priya.** The event pipeline stats
   (2M events/day, 99.99% uptime) should appear. The tech talks should
   be mentioned with the concrete detail (12 sessions). The mentoring
   outcome (two promotees) should be included.

3. **Tone matches the person and channel.** Slack is informal — this
   shouldn't read like an HR email. It should feel like a real person
   wrote it about someone they respect.

4. **Closes with well-wishes and a call to celebrate.** Not "we wish
   her well in future endeavours" — something warmer and more specific.

5. The output should NOT:
   - Use "valued member of the team" or similar generic phrases
   - Be longer than ~150 words (it's Slack, not a eulogy)
   - Bury the departure news after two paragraphs of praise
   - Sound like it was written by HR
