This creates a flask script that listens for stuff under a certain link and outputs it to a file. 

example of using this:

```sh
pb flask/listen
flisten myfile
frun listener.py
while inotifywait -e close_write myfile.txt; do
 echo "$(tail -1 myfile.txt) got added to the file, now process it"
done
```