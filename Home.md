# Instructions #

This is the site shown at [http://www.oris-tool.org/](http://www.oris-tool.org/).
It is realized using [Git Hub pages](https://pages.github.com/) and the static web page framework [jekyllRB](https://jekyllrb.com/). Note that the site shows the content of the master branch.

If you want to execute locally the site for the first time, follow this steps:

1. Install RVM:
`https://rvm.io/rvm/install`
`curl -sSL https://get.rvm.io | bash`
2. Clone the repository, enter in the main folder and launch RVM (RVM should ask you to create a new gemset and to install ruby)
3. Install bulder:
`gem install bundler`
4. Install dependencies:
`bundle`
5. Execute jekyll:
`jekyll serve`
6. Open [http://localhost:4000](http://localhost:4000)