A rough list of existing GitHub issues, StackOverflow questions, blog posts, Twitter threads, etc. that mention UX issues in pip in particular (and, inevitably, Python packaging and distribution in general). Work in progress toward https://wiki.python.org/psf/Pip2020DonorFundedRoadmap .

#### "starter" notes from @pradyunsg

I think the ["Improve User Experience"](https://github.com/pypa/pip/milestone/10) would be a good place to go after looking at this list. There's some overlap with that list of issues and the ones I've listed here:

- User facing interface for building Python packages
  - The tip of this iceberg is here: https://github.com/pypa/pip/issues/6041
  - Eventually became a discuss.python.org thread: https://discuss.python.org/t/2062
  - Also related: https://github.com/pypa/pip/issues/6817
  - Also related sub-iceberg: https://discuss.python.org/t/2570
- Revisiting pip's output format
  - An old issue with some of the past discussion: https://github.com/pypa/pip/issues/4649
    - Related note about why the structure proposed there wouldn't work.
    - https://github.com/pypa/pip/issues/4649#issuecomment-333690763
  - A proper dependency resolver will not fit into our current approach very well.
    - We'd probably want a high-bandwidth discussion on this.
- Identifying what functionality is "key" to most of our users
   - Old issue tracking that: https://github.com/pypa/pip/issues/6182
     - (there's not much context there, so elaborating here)
   - pip has a large-ish CLI surface area
     - Lots of flags/options which result in nuanced behaviors.
     - Difficult to identify what functionality is used by our users.
     - Difficult to identify what functionality doesn't work as per user expectations.
   - Goal would be to understand the CLI-based workflows better, to later simplify it CLI.
     - see also: https://github.com/pypa/pip/issues/6099

#### Mailing list threads and other conversations/posts

* [Nathaniel Smith's "idealized lifecycle of a Python project" and related notes](https://mail.python.org/archives/list/distutils-sig@python.org/message/YFJITQB37MZOPOFJJF3OAQOY4TOAFXYM/)
* [Brett Cannon on why you should use `python -m pip`](https://snarky.ca/why-you-should-use-python-m-pip/) rather than just `pip` on the command line (note that most people do not do this and it would be a big education task to persuade more users to do this), and [associated Twitter thread](https://twitter.com/brettsky/status/1162506504999596033)
* ["Drawing a line to the scope of Python packaging" discussion](https://discuss.python.org/t/drawing-a-line-to-the-scope-of-python-packaging/883/88)
* [Nick Coghlan on the packaging ecosystem](https://www.curiousefficiency.org/posts/2016/09/python-packaging-ecosystem.html)
* [Bernat Gabor on the state of Python packaging](https://www.bernat.tech/pep-517-and-python-packaging/), [past, present, and future](https://www.bernat.tech/pep-517-518/), and [growing pains](https://www.bernat.tech/growing-pain/)
* [this issues-only repo as a whole](https://github.com/pypa/packaging-problems/issues/)
* [PyVideo conference videos about pip](https://pyvideo.org/tag/pip/) and [packaging](https://pyvideo.org/tag/packaging/)
* https://github.com/themanifest/package-management-glossary
