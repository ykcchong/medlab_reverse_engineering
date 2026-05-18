# Waters QLD file

It is a microsoft OLE2 compound document. 
It contains substreams which are LZSS-compressed, and then XOR-encrypted with a single byte key 0x65 (i.e. "e")

There are INI-like sections and then dBase-III style record tables. 

With these, it should be easy to vibe-code anything to read the files. 