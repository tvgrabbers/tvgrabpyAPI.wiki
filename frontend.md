##Creating a Frontend

###The Dutch/Flemish frontend
```
#!/usr/bin/env python2
# -*- coding: utf-8 -*-

# Python 3 compatibility
from __future__ import unicode_literals

# Modules we need
import sys, locale, tvgrabpyAPI

try:
    unichr(42)
except NameError:
    unichr = chr    # Python 3

# check Python version
if sys.version_info[:3] < (2,7,9):
    sys.stderr.write("tv_grab_py_API requires Pyton 2.7.9 or higher\n")
    sys.exit(2)

if sys.version_info[:2] >= (3,0):
    sys.stderr.write("tv_grab_py_API does not yet support Pyton 3 or higher.\nExpect errors while we proceed\n")

locale.setlocale(locale.LC_ALL, '')

if tvgrabpyAPI.version()[1:4] < (1,0,0):
    sys.stderr.write("tv_grab_nl3_py requires tv_grab_py_API 1.0.0 or higher\n")
    sys.exit(2)

class Configure(tvgrabpyAPI.Configure):
    def __init__(self):
        # We need these in __init__ to determin log names etc. If not set here prior to running __init__ we use defaults
        self.name ='tv_grab_nl3_py'
        self.datafile = 'tv_grab_nl'
        tvgrabpyAPI.Configure.__init__(self)
        # Version info and description from the frontend as returned by the version function
        self.country = 'The Netherlands'
        self.description = 'Dutch/Flemish grabber combining multiple sources.'
        self.major = 3
        self.minor = 0
        self.patch = 0
        self.patchdate = u'20160619'
        self.alfa = True
        self.beta = True
        # The default timezone to use in the xmltv output file. Can be overruled in the users configuration.
        self.opt_dict['output_tz'] = 'Europe/Amsterdam'
        # Where to get the json datafile and updates (if different from the API location)
        self.source_url = 'https://raw.githubusercontent.com/tvgrabbers/sourcematching/master'
        self.update_url = 'https://github.com/tvgrabbers/tvgrabnlpy/releases/latest'
        self.compat_text = '.tvgids.nl'

# end Configure()

# allow this to be a module
if __name__ == '__main__':
    config = Configure()
    x = tvgrabpyAPI.grabber_main(config)
    config.close()
    sys.exit(x)
```