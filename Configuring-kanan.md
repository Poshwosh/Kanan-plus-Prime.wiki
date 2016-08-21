Kanan is configurable by the 3 text documents: `coalesce.txt`, `delayed.txt`, and `disabled.txt`. These documents should be in the same directory as `kanan.py`.  

Here is a short description of what each of the documents do.
* `coalesce.txt` will coalesce all scripts who's filename appears in the document into a single script to be executed automatically.
* `delayed.txt` will delay running all the scripts who's filename appears in the document until all the non-delayed scripts have been ran.
* `disabled.txt` will force kanan to ignore all the scripts who's filename appears in the document.