#ROMocracy
When in doubt, let the bytes vote.
ROMocracy is a VB.NET console utility that reconstructs a reliable ROM image from multiple binary dumps using per-byte majority voting.
The tool loads all binary files in a folder, compares them byte-by-byte at each offset, and selects the value that appears most frequently. The result is a reconstructed “consensus” image along with a detailed report showing vote breakdowns and per-file agreement statistics.

Features
Byte-by-byte comparison across multiple dumps
Deterministic majority selection (with tie handling)
Generates a reconstructed majority ROM
Produces a detailed difference report
Per-file match percentage statistics
Handles unequal file sizes safely (compares up to smallest file)

Use Cases
Validating multiple ROM dumps
Recovering from marginal or noisy reads
