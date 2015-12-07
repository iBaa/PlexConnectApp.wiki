### Presenter.
```
load(view, pmsId, pmsPath)
loadAndSwap(view, pmsId, pmsPath)
loadMenuContent(view, pmsId, pmsPath)
loadContext(view, pmsId, pmsPath)
closeContext()
loadParade(view, pmsId, pmsPath)
```

### videoPlayer.
```
play(pmsId, pmsPath, arg)
```
- optional `arg`: `resume`, `startAt, [ix]`, `shuffle`

### audioPlayer.
```
play(pmsId, pmsPath, arg)
```
- optional `arg`: `resume`, `startAt, [ix]`, `shuffle`

```
nowPlaying()
```

### photoPresenter.
```
show(pmsId, pmsPath)
slideShow(pmsId, pmsPath)
```

### Settings.
```
toggle(event)
```

### MyPlex support
```
discover(event)
myPlexSignInOut(event)
```
