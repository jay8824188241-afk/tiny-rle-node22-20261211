# Tiny RLE — Shortest Node 22 Run-Length Encoder

A golfed Node 22 program that run-length encodes lines of capital letters in a single regex pass: it reads the sole file in `/input`, drops the count line, replaces each run with its length and letter, and writes the result to the same filename in `/output`.

Run: `node main.ts`
