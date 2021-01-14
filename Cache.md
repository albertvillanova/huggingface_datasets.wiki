The datasets library uses three caches:
- one to store the datasets data,
- one to store the metrics data and
- one to store the modules (either datasets or metrics python scripts).

By default each one of these caches is a directory in the Huggingface cache home directory (by default ~/.cache/huggingface).

The three directories are named:
- datasets,
- metrics and 
- modules. 
We try to have them separate so that if users ever want to clear the data cache but keeping the modules for example they can do that easily.

