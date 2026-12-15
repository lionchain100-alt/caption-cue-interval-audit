# Caption cue interval audit

A caption file can be technically readable while still containing intervals that cannot fit the delivered clip. This small, dependency-free Python example checks already-parsed cue records. It deliberately separates arithmetic and ordering from the creative question of whether a word was spoken at the right instant.

I am Leon Reed, maker of MyAIRap.video. AI helped draft this original example and documentation. The synthetic fixtures were run locally on 2026-12-15. They contain invented words and integer timestamps, not production captions, customer data, application source or a new generation result.

## What this example checks

Each input record is `(start_ms, end_ms, text)`. Times are integer milliseconds; booleans are rejected even though Python treats them as integers. The media duration must be positive. A zero-length or backwards interval is invalid. A cue ending after the media ends is reported. Empty text and cues supplied out of start-time order are reported separately.

Overlap is an explicit policy choice. Some caption formats and uses permit simultaneous cues, so the function does not declare overlap universally wrong. Set `allow_overlap=True` for that use. With overlap disallowed, the checker tracks the largest preceding end time, not only the immediately preceding cue. That distinction catches a long cue containing two shorter ones. Adjacent intervals that meet at an endpoint do not overlap.

## Run it

Save the following complete code as `cue_audit.py`, then run `python cue_audit.py` with Python 3. It makes no network calls, installs no packages, opens no media files and consumes no API credits. The expected message is `12 synthetic cue checks passed`.

```python
"""Check simple (start_ms, end_ms, text) caption cues, not SRT/WebVTT syntax."""
def audit(cues, duration_ms, allow_overlap=False):
    if not isinstance(duration_ms, int) or isinstance(duration_ms, bool) or duration_ms <= 0:
        raise ValueError('duration_ms must be a positive integer')
    issues = []
    previous_start = -1
    active_end = -1
    for index, (start, end, text) in enumerate(cues, 1):
        if any(not isinstance(t, int) or isinstance(t, bool) for t in (start, end)):
            issues.append((index, 'non_integer_time'))
            continue
        if start < 0 or end <= start:
            issues.append((index, 'invalid_interval'))
            continue
        if end > duration_ms:
            issues.append((index, 'past_media_end'))
        if start < previous_start:
            issues.append((index, 'out_of_order'))
        if not allow_overlap and start < active_end:
            issues.append((index, 'overlap'))
        if not isinstance(text, str) or not text.strip():
            issues.append((index, 'empty_text'))
        previous_start = start
        active_end = max(active_end, end)
    return issues

if __name__ == '__main__':
    cases = [
        ([(0,500,'Hi'),(500,1000,'There')],1000,False,[]),
        ([(0,1000,'Hi'),(900,1200,'There')],1500,False,[(2,'overlap')]),
        ([(0,1000,'Hi'),(900,1200,'There')],1500,True,[]),
        ([(0,2000,'A'),(500,600,'B'),(700,800,'C')],2000,False,[(2,'overlap'),(3,'overlap')]),
        ([(-1,500,'A')],1000,False,[(1,'invalid_interval')]),
        ([(500,500,'A')],1000,False,[(1,'invalid_interval')]),
        ([(0,1001,'A')],1000,False,[(1,'past_media_end')]),
        ([(0,500,' ')],1000,False,[(1,'empty_text')]),
        ([(500,600,'A'),(0,100,'B')],1000,True,[(2,'out_of_order')]),
        ([(0.1,500,'A')],1000,False,[(1,'non_integer_time')]),
        ([(False,500,'A')],1000,False,[(1,'non_integer_time')]),
        ([],1000,False,[]),
    ]
    for cues, duration, overlap, expected in cases:
        assert audit(cues, duration, overlap) == expected
    print('12 synthetic cue checks passed')
```

## Reading the results

Issue tuples use one-based cue numbers. A cue can have several independent issues. Records with unusable timing values are skipped after their timing issue so they do not corrupt the ordering and overlap state. The input shape is intentionally simple: callers must provide triples. This is not a forgiving importer for arbitrary subtitle files, nor a complete SRT or WebVTT validator.

A clean report establishes only the chosen interval rules. It does not transcribe the sound, compare lyrics, validate pronunciation, detect a changed recording or establish lip sync. Listen to the complete clip and inspect its ending. If the clip is trimmed or retimed, repeat the timing check against that delivered version rather than assuming the original review transfers.

For the creator context that motivated the separate review steps, see the [photo-to-Rap tutorial](https://myairap.video/tutorial). That is a maker-owned product reference, not an endorsement by the hosting platform or a claim that this sample code is the production implementation. The checker can be read and evaluated independently of the product.
