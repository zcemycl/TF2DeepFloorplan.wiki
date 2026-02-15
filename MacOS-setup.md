Please follow this guide. Make sure conda is arm64 with `conda info`. 
Also, use 
```
conda install -c apple tensorflow-deps
python3 -m pip install tensorflow-macos tensorflow-metal
```

- https://developer.apple.com/metal/tensorflow-plugin/
- https://developer.apple.com/forums/thread/697846

### Storage Optimisation
- ~/Library
- ~/Documents
- Clean up brew packages by
  ```
  brew info {package} # find location and details
  brew list
  brew cleanup
  ```
- Rank file size by 
  ```
  du -h -d 1 | sort -h
  ```
- Reduce docker `Virtual disk limit` (This contributes a lot to system data)
- Clean up cache files in projects. 
  ```
  find . | grep -E "(/__pycache__$|\.pyc$|\.pyo$|\.terraform$)" | xargs rm -rf
  ```


### Docker
- `docker builder prune`

### Windows management
- Install rectangle!
  ```
  brew install --cask rectangle
  ```