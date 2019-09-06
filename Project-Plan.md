| Date | Analysis                | Software    | Run time                                               | # cores | Status      |
|-----------|-------------------------|-------------|--------------------------------------------------------|---------|-------------|
| May 14   | Reads Quality Control   | FastQC      | ~1-10 min/file                                                 | 1       | Completed |
| May 16   | Reads Preprocessing     | Trimmomatic | ~0.5 min/file                                         | 2       | Completed |
| May 17  | DNA Assembly            | SPAdes      | ~12 h                                                 | 12      | Completed |
| May 20  | DNA Assembly            | SOAPdenovo  | ~1.5 h                                                 | 6       | Completed |
| May 22  | GapCloser            | SOAPdenovo  | ~25 h                                                 | 4       | Completed |
| May 22  | DNA Assembly Validation | MUMmerplot  | SPAdes: ~3 h <br> SOAPdenovo: ~10 min                                                   | 2       | Completed |
| May 23  | RNA Assembly            | Trinity     | ~4 h                                                 | 6       | Completed |
| May 22    | Annotation              | Maker2      | First round: ~1 h <br> Following rounds after SNAP: ~30 min <br> Last round after AUGUSTUS: ~1 h | 4       | Completed |
| May 25     | Aligner                 | TopHat      | WGS: ~1 h/file                                            | 4       | Completed |
| May 27    | Differential Expression | HTSeq <br> DESeq2 | ~6 min                                                 | 2       | Completed |