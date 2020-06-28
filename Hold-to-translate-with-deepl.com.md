## Dependencies
* `xsel`
* `google-chrome`


```yaml
hold:
  3:
    command: test -n "$(xsel -p)" && echo $(xsel -p) | ruby -ne 'p URI.encode $_' | xargs -I{} google-chrome --new-window --app=https://www.deepl.com/translator#auto/auto/{}
```