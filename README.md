# HN Thread Intelligence Tool

Give it a topic, for example "SQLite in production", and it pulls the relevant Hacker News discussions and turns the comments into a structured digest: the main themes, where people agree and disagree, first-hand experience reports, alternatives people suggest, and what nobody covered. You can then ask follow-up questions, and the answers are drawn only from the fetched comments, not from the model's own knowledge.

Built for the SUTT ML vertical recruitment task, BITS Pilani.

## Running it

Requires Python 3.10+ and a SambaNova API key (the free tier is enough).

```bash
git clone https://github.com/GauranshBansal07/SUTT_ML_TaskI.git
cd SUTT_ML_TaskI
pip install aiohttp openai
export SAMBANOVA_API_KEY=your-key
python main.py
```

Enter a topic, or press Enter for "SQLite in production". The digest prints first, then a chat prompt opens. Type `exit` to quit.

A typical run on the default topic fetches 15–25 stories, produces 200–400 chunks, and finishes the digest in under two minutes. Nearly all of that time is waiting on the LLM API.

## How it works

```
main.py         orchestrates the pipeline and the CLI
fetcher.py      finds stories and downloads their comment trees
chunker.py      turns comment trees into conversation chains
digest.py       extracts claims, then synthesises the digest
store.py        keyword index over the chunks
chat.py         grounded follow-up Q&A
llm_backend.py  SambaNova client (Llama 3.3 70B), retries, JSON parsing
```

**1. Fetching.** Three Algolia searches run in parallel: by relevance, by date, and within comments. The last one matters because a discussion about SQLite often lives under a story with a different title. For each story, Algolia's items endpoint returns the whole comment tree in one request, instead of one Firebase call per comment. HTML is stripped and deleted or dead comments are dropped while the tree is walked.

**2. Chunking.** A reply like "this is wrong" means nothing without its parent, so the unit of meaning is a conversation chain, not a single comment. Every root-to-leaf path becomes a chunk, capped at depth 6, since deeper threads are almost always tangents. Each chunk carries engagement signals from its subtree: reply count, branching factor (a rough measure of controversy), number of distinct authors, and time span. In stories with 30+ top-level comments, top-level comments that got no replies are dropped. In small stories everything is kept, because a one-liner might be the only data point.

**3. Digest.** All the chunks don't fit in one prompt, so it's done in two passes:
- **Extract.** Chunks are first filtered by query keywords, then ranked by `subtree_size + 2 × branching + authors`. The top 60 go out in batches of 10, in parallel, and the model pulls out typed claims (opinion, experience, recommendation, warning) and flags contradictions.
- **Synthesise.** A single call groups all the claims into the digest.

If fewer than half the extraction batches succeed, usually because of rate limits, the digest is marked incomplete rather than presented as if it covered everything.

**4. Chat.** Each question is answered from the digest plus the 10 chunks with the most keyword overlap, along with the last 4 turns of conversation. The system prompt makes the model:
- say "the fetched threads don't discuss this" when the data has no answer;
- present both sides when people disagree;
- correct a leading question rather than agree with it ("so everyone hates X?" when opinion was mixed).

## Trade-offs and limitations

- Retrieval is keyword overlap, not embeddings. That keeps dependencies down to two packages, and it works because every chunk is already on-topic. It does miss paraphrases, though ("concurrent writes" won't match "WAL contention").
- Older chat turns are dropped, not summarised. Questions that refer back further than 4 turns rely on the digest still containing the relevant point.
- Chunk scoring favours heavily debated threads, so a sharp comment that nobody replied to can be ranked out.
- There is no automatic evaluation of digest quality.
