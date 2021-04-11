# Examples
### Get data from the database
```python
firebase.get("testtag", "DATAvariable"[, bg=False, id=0])
print(firebase.DATAvariable) #None if no data found

firebase.getfile("testtag", "DATAfile.txt"[, bg=False, id=0])
myfile=open("DATAfile.txt")
print(myfile.read())
myfile.close()
```
### Upload data to the database
```python
firebase.put("testtag", "testtdata"[, bg=True, id=0])
firebase.put("testtag", {"tag1": "data1", "tag2": "data2"}"[, bg=True, id=0])

firebase.addto("testtag", "data1"[, bg=True, id=0])
```
### Delete data from the database
```python
firebase.delete("testag"[, bg=True, id=0])
```