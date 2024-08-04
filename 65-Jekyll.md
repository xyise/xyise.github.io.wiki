* In 20.04, install 3.x using instruction [here](https://phoenixnap.com/kb/install-ruby-ubuntu)

```
echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

* I am sticking to the *minima* theme. To modify further, download the theme from [here](https://github.com/jekyll/minima) and copy stuffs including `_includes`, `_layouts`, `_sass`, `assets` folders over. 
* To start a local server: `bundle exec jekyll serve`
* To use `mathjax` 3: 
  * add the following lines at the bottom of `_layouts/default.html`
  ```
  <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
  <script type="text/javascript" id="MathJax-script" async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
  </script>
  <script>
    MathJax = {
      loader: {load: ['[tex]/ams']},
      tex: {
        inlineMath: [['$', '$'], ['\\(', '\\)']], 
        packages: {'[+]': ['ams']},
        tags: 'ams'
      }
    };
  </script>
  <script id="MathJax-script" async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js">
  </script>
  ```
  * add this to `_config.yml`
  ```
   # Defaults
  defaults:
  # _posts
    - scope:
        path: ""
        type: posts
      values:
        mathjax: true
  ```
* Set header page links set like below. Otherwise, all markdown files are included (annoyingly).  
```
header_pages:
  - gists.markdown
  - cv.markdown
  - about.markdown
```