# Anaconda



```
###############################################################
# Anaconda 
# https://kapeli.com/cheat_sheets/Conda.docset/Contents/Resources/Documents/index
###############################################################
ac_help(){
  echo ""
  echo "conda info"
  echo "conda create aName python=3.7 "
  echo "conda create aName python=3.7 anaconda "
  echo ""
  echo "conda env list"
  echo "conda env remove --name aName"
  echo ""
  echo "conda activate aName "
  echo "conda deactivate "
  echo ""
}

ac_act(){
  case "$1" in
    ac ) ac_help ;;
    ac-info ) conda info ;;
    ac-env  ) conda info --envs ;;
    ac-new ) conda create --name $2 python=3.6 ;;
    ac-del ) conda remove --name $2 --all ;;
    ac-ac  ) conda activate $2 ;;
    ac-de  ) conda deactivate ;;
  esac
}
```