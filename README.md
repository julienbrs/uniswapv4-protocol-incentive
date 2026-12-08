# Uniswap v4 Indexing Engine

Technical case study by Julien Bourseau for Merkl.

The proposal rewards active LP positions in an ETH/USDC pool for accepting a withdrawal notice period. A Uniswap v4 hook enforces the delay, while an off-chain indexer and reward engine reconstruct positions and calculate cumulative rewards. Campaign rewards stop when an LP requests an exit.

This repository contains the design and data model. It does not contain an implemented indexer or deployed smart contracts.

## Files

- [main.pdf](main.pdf): the report.
- [main.tex](main.tex): the report's complete LaTeX source, including the TikZ diagrams.
- [contracts-and-services.png](contracts-and-services.png): the contracts and services diagram.
- [annexes/schema.prisma](annexes/schema.prisma): the PostgreSQL data model, using Prisma 7 syntax.
- [annexes/contraintes.sql](annexes/contraintes.sql): additional PostgreSQL checks and a partial unique index that complement the Prisma model.
