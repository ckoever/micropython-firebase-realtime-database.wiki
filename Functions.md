# Functions
### setURL
```python
firebase.setURL(URL)
```
Set the current Firebase URL.
### get
```python
firebase.get(PATH, DUMP, bg=False, id=0)
```
Takes the given storage location `PATH`, gets the data from there and stores it as `DUMP`. The data can later be read out by `firebase.[DUMP]`.
  - Optional run in the background with the keyword `bg`.
  - Set socket id with the keyword `id`. This makes it possible to establish multiple connections to the server instead of just one. Recommended if you know what you are doing, only makes sense if the command is running in the background.
    - Example: 
    ```python
    firebase.get("testtag1", "VAR1", bg=True, id=0)
    firebase.get("testtag2", "VAR2", bg=True, id=1) #runs at the same time
    time.sleep(10) #Do some other things, or wait a bit, or use bg=False with id=0
    print("1:"+firebase.VAR1+" 2:"+firebase.VAR2)
    ```
### getfile
```python
firebase.get(PATH, FILE, bg=False, id=0)
```
Takes the given storage location `PATH`, gets the data from there and stores it as file at the location `FILE`. Recommeded to download larger amounts of data to avoid ram overflow.
  - Optional run in the background with the keyword `bg`.
  - Set socket id with the keyword `id`. This makes it possible to establish multiple connections to the server instead of just one. Recommended if you know what you are doing, only makes sense if the command is running in the background.
    - Example: 
    ```python
    firebase.getfile("testlarge1", "FILE1.txt", id=0)
    firebase.getfile("testlarge2", "FILE2.txt", id=1) #runs at the same time
    time.sleep(20) #Do some other things, or wait a bit, or use bg=False with id=0
    LOCAL_FILE1=open("FILE1.txt")
    LOCAL_FILE2=open("FILE2.txt")
    print("1:"+LOCAL_FILE1.read()+" 2:"+LOCAL_FILE2.read())
    LOCAL_FILE1.close()
    LOCAL_FILE2.close()
    del LOCAL_FILE1
    del LOCAL_FILE2
    ```
### put
```python
firebase.put(PATH, DATA, bg=True, id=0)
```
Takes the given storage location `PATH` and uploads the given text `DATA` there.
  - Optional run in the background with the keyword `bg`.
  - Set socket id with the keyword `id`. This makes it possible to establish multiple connections to the server instead of just one. Recommended if you know what you are doing, only makes sense if the command is running in the background.
    - Example: 
    ```python
    firebase.put("testtag1", "1", id=0)
    firebase.put("testtag2", "2", id=1) #runs at the same time
    ```
### patch
```python
firebase.patch(PATH, DATA, bg=True, id=0)
```
Takes the given storage location `PATH` and uploads the given text `DATA` there.
  - Optional run in the background with the keyword `bg`.
  - Set socket id with the keyword `id`. This makes it possible to establish multiple connections to the server instead of just one. Recommended if you know what you are doing, only makes sense if the command is running in the background.
    - Example: 
    ```python
    firebase.patch("testtag1", "1", id=0)
    firebase.patch("testtag2", "2", id=1) #runs at the same time
    ```
### addto
```python
firebase.addto(PATH, DATA, bg=True, id=0)
```
Takes the given storage location `PATH` and uploads the given text `DATA` there.
  - Optional run in the background with the keyword `bg`.
  - Set socket id with the keyword `id`. This makes it possible to establish multiple connections to the server instead of just one. Recommended if you know what you are doing, only makes sense if the command is running in the background.
    - Example: 
    ```python
    firebase.addto("testtag1", "1", id=0)
    firebase.addto("testtag2", "2", id=1) #runs at the same time
    ```
### delete
```python
firebase.addto(PATH, bg=True, id=0)
```
Takes the given storage location `PATH` deletes the data there.
  - Optional run in the background with the keyword `bg`.
  - Set socket id with the keyword `id`. This makes it possible to establish multiple connections to the server instead of just one. Recommended if you know what you are doing, only makes sense if the command is running in the background.
    - Example: 
    ```python
    firebase.delete("testtag1", id=0)
    firebase.delete("testtag1", id=0) #runs at the same time
    ```