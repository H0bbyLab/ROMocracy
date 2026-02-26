#ROMocracy
When in doubt, let the bytes vote.
ROMocracy is a VB.NET console utility that reconstructs a reliable ROM image from multiple binary dumps using per-byte majority voting.
The tool loads all binary files in a folder, compares them byte-by-byte at each offset, and selects the value that appears most frequently. The result is a reconstructed “consensus” image along with a detailed report showing vote breakdowns and per-file agreement statistics.
