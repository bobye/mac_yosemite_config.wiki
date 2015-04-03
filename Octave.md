```
brew tap homebrew/science
```
## External Packages
```
statistics, images
```
## Graphics Solutions
- using gnuplot [default, with gui support]
  + install AquaTerm:
    `brew install Caskroom/cask/aquaterm`
  + install octave:
    `brew reinstall octave --with-aquaterm`
  + install gnuplot:
    `brew reinstall gnuplot --with-aquaterm`
- native graphics fltk
  + install octave: 
    `brew reinstall octave --with-native-graphics`
  + known bugs:
     * [43968](http://savannah.gnu.org/bugs/?43968)
     * [41141](http://savannah.gnu.org/bugs/?41141)