# AI Semantic Search

A small Python notebook that finds text with a similar meaning to your query, even when the words are different.

Example: the query "What caused the 1929 Great Depression?" returns "Why did the world enter a global depression in 1929 ?" as the top match, with a similarity score of 0.92.

[Video walkthrough](https://youtu.be/OC9-QZ2aY-U)

## How it works

1. Load the first 1,000 questions from the TREC dataset.
2. Turn them into embeddings with OpenAI's `text-embedding-ada-002`, in batches of 32.
3. Store the embeddings and the original text in a Pinecone index (cosine similarity).
4. Embed the query and return the 5 closest questions.

## Run it

Create an [OpenAI API key](https://platform.openai.com/api-keys) and a [Pinecone API key](https://app.pinecone.io), then set them before starting Jupyter:

    export OPENAI_API_KEY=your_key
    export PINECONE_API_KEY=your_key

Open `AI-SEMANTIC-SEARCH.ipynb` and run the cells in order. The notebook was written in 2023 and uses the client versions from that time, so newer versions need small changes.

## Next step

A simple page where people can type a query and see the results.

## Reference

[Pinecone's OpenAI guide](https://docs.pinecone.io/docs/openai)
