# Open-trade receipts (append-only)

Each line of open_trades.jsonl is a paper trade that was already OPEN when the line was committed. The git history is never rewritten, so GitHub's push time proves the trade existed before its market closed.
