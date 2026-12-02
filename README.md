# regretlog

**An append-only log of decisions the agent would now reverse, with the evidence.**

Records a decision that was reversed, with the evidence that changed it. Identical old and new text is rejected.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_regretlog.py
```

## API

`reverse_decision`

## License

MIT
