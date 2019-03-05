token : /?token=DeepRain

### Start Notebook on VM:

```
$ jupyter notebook --no-browser --port=8889 --NotebookApp.token="DeepRain"

$ jobs
$ disown  -h  %1
```

### connect from Remote-PC (Windows):
* start cmd.exe
```
ssh -N -f -L localhost:8888:localhost:8889 clusteruser@VM_IP
```
* VM_IP durch IP ersetzen
* anschließend bestätigen und clusteruser pw eingeben.

Anschließend kann Jupyter-Notebook über den Browser geöffnet werden mit:
```
localhost:8888
```
Der Token, falls gefragt, lautet: DeepRain