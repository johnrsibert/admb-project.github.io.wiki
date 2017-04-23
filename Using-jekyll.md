After a lot of messing around it became clear that jekyll is not compatible with the latest release of ruby or with the version installed on my computer, running linux mint. So I downloaded [ruby-2.3.0](https://cache.ruby-lang.org/pub/ruby/2.3/ruby-2.3.0.tar.gz) and built from source. Not to difficult. This is what I had to do to get jekyll to serve the page following the 5 steps at [Jeckyll Quick Start guide](https://jekyllrb.com/) 

1. $ gem install jekyll bundler
1. $ jekyll new my-awesome-site
1. $ cd my-awesome-site
1. my-awesome-site $ bundle exec jekyll serve
1. => Now browse to http://localhost:4000
1. Oh yeah. You also need apache or similar to browse your local host

Each step produced a bunch of errors for which google searches provided answers
***

    Step 1
    $ gem install jekyll bundler
    ERROR:  While executing gem ... (Gem::FilePermissionError)
        You don't have write permissions for the /usr/local/lib/ruby/gems/2.3.0 directory.
    
    $ sudo gem install jekyll bundler
    ERROR:  While executing gem ... (TypeError)
        no implicit conversion of nil into String
    
    
    $ sudo gem update
    Updating installed gems
    Updating bigdecimal
    Fetching: bigdecimal-1.3.2.gem (100%)
    Building native extensions.  This could take a while...
    Successfully installed bigdecimal-1.3.2
    Parsing documentation for bigdecimal-1.3.2
    Installing ri documentation for bigdecimal-1.3.2
    Installing darkfish documentation for bigdecimal-1.3.2
    Done installing documentation for bigdecimal after 1 seconds
    Parsing documentation for bigdecimal-1.3.2
    Done installing documentation for bigdecimal after 0 seconds
    Updating io-console
    Fetching: io-console-0.4.6.gem (100%)
    Building native extensions.  This could take a while...
    Successfully installed io-console-0.4.6
    Parsing documentation for io-console-0.4.6
    Installing ri documentation for io-console-0.4.6
    Installing darkfish documentation for io-console-0.4.6
    Done installing documentation for io-console after 0 seconds
    Parsing documentation for io-console-0.4.6
    Done installing documentation for io-console after 0 seconds
    Updating json
    Fetching: json-2.1.0.gem (100%)
    Building native extensions.  This could take a while...
    Successfully installed json-2.1.0
    Parsing documentation for json-2.1.0
    Installing ri documentation for json-2.1.0
    Installing darkfish documentation for json-2.1.0
    (eval):7: warning: circular argument reference - max_nesting
    (eval):64: warning: circular argument reference - match_string
    (eval):64: warning: circular argument reference - match_string
    Done installing documentation for json after 1 seconds
    Parsing documentation for json-2.1.0
    Done installing documentation for json after 0 seconds
    Updating minitest
    Fetching: minitest-5.10.1.gem (100%)
    Successfully installed minitest-5.10.1
    Parsing documentation for minitest-5.10.1
    Installing ri documentation for minitest-5.10.1
    Installing darkfish documentation for minitest-5.10.1
    Done installing documentation for minitest after 1 seconds
    Parsing documentation for minitest-5.10.1
    Done installing documentation for minitest after 0 seconds
    Updating psych
    Fetching: psych-2.2.4.gem (100%)
    Building native extensions.  This could take a while...
    Successfully installed psych-2.2.4
    Parsing documentation for psych-2.2.4
    Installing ri documentation for psych-2.2.4
    Installing darkfish documentation for psych-2.2.4
    Done installing documentation for psych after 1 seconds
    Parsing documentation for psych-2.2.4
    Done installing documentation for psych after 0 seconds
    Updating rdoc
    Fetching: rdoc-5.1.0.gem (100%)
    rdoc's executable "rdoc" conflicts with /usr/local/bin/rdoc
    Overwrite the executable? [yN]  y
    rdoc's executable "ri" conflicts with /usr/local/bin/ri
    Overwrite the executable? [yN]  y
    Successfully installed rdoc-5.1.0
    Parsing documentation for rdoc-5.1.0
    Installing ri documentation for rdoc-5.1.0
    Installing darkfish documentation for rdoc-5.1.0
    (eval):3: warning: string literal in condition
    (eval):2: warning: string literal in condition
    Done installing documentation for rdoc after 10 seconds
    Parsing documentation for rdoc-5.1.0
    Done installing documentation for rdoc after 6 seconds
    Updating test-unit
    Fetching: power_assert-1.0.1.gem (100%)
    Successfully installed power_assert-1.0.1
    Fetching: test-unit-3.2.3.gem (100%)
    Successfully installed test-unit-3.2.3
    Parsing documentation for power_assert-1.0.1
    Installing ri documentation for power_assert-1.0.1
    Installing darkfish documentation for power_assert-1.0.1
    Parsing documentation for test-unit-3.2.3
    Installing ri documentation for test-unit-3.2.3
    Installing darkfish documentation for test-unit-3.2.3
    Done installing documentation for power_assert, test-unit after 2 seconds
    Parsing documentation for power_assert-1.0.1
    Parsing documentation for test-unit-3.2.3
    Done installing documentation for power_assert, test-unit after 1 seconds
    Gems updated: bigdecimal io-console json minitest psych rdoc power_assert test-unit
    
    $ sudo gem install jekyll bundler
    ERROR:  While executing gem ... (TypeError)
        no implicit conversion of nil into String
    
    $ sudo gem update --system
    Updating rubygems-update
    Fetching: rubygems-update-2.6.11.gem (100%)
    Successfully installed rubygems-update-2.6.11
    Parsing documentation for rubygems-update-2.6.11
    Installing ri documentation for rubygems-update-2.6.11
    Installing darkfish documentation for rubygems-update-2.6.11
    Done installing documentation for rubygems-update after 33 seconds
    Parsing documentation for rubygems-update-2.6.11
    Done installing documentation for rubygems-update after 0 seconds
    Installing RubyGems 2.6.11
    RubyGems 2.6.11 installed
    Parsing documentation for rubygems-2.6.11
    Installing ri documentation for rubygems-2.6.11
    
    === 2.6.11 / 2017-03-16
    
    Bug fixes:
    
    * Fixed broken tests on ruby-head. Pull request #1841 by
      SHIBATA Hiroshi.
    * Update vendored Molinillo to 0.5.7. Pull request #1859 by Samuel
      Giddins.
    * Avoid activating Ruby 2.5 default gems when possible. Pull request #1843
      by Samuel Giddins.
    * Use improved resolver sorting algorithm. Pull request #1856 by
      Samuel Giddins.
    
    === 2.6.10 / 2017-01-23
    
    Bug fixes:
    
    * Fix `require` calling the wrong `gem` method when it is overridden.
      Pull request #1822 by Samuel Giddins.
    
    === 2.6.9 / 2017-01-20
    
    Bug fixes:
    
    * Allow initializing versions with empty strings. Pull request #1767 by
      Luis Sagastume.
    * Fix TypeError on 2.4. Pull request #1788 by Nobuyoshi Nakada.
    * Don't output mkmf.log message if compilation didn't fail. Pull request
      #1808 by Jeremy Evans.
    * Fixed broken links and overzealous URL encoding in gem server. Pull
      request #1809 by Nicole Orchard.
    * Update vendored Molinillo to 0.5.5. Pull request #1812 by Samuel
      Giddins.
    * RakeBuilder: avoid frozen string issue. Pull request #1819 by Olle
      Jonsson.
    
    === 2.6.8 / 2016-10-29
    
    Bug fixes:
    
    * Improve SSL verification failure message. Pull request #1751
      by Eric Hodel.
    * Ensure `to_spec` falls back on prerelease specs. Pull request
      #1755 by André Arko.
    * Update vendored Molinillo to 0.5.3. Pull request #1763 by
      Samuel Giddins.
    
    === 2.6.7 / 2016-09-26
    
    Bug fixes:
    
    * Install native extensions in the correct location when using the
      `--user-install` flag. Pull request #1683 by Noah Kantrowitz.
    * When calling `Gem.sources`, load sources from `configuration`
      if present, else use the default sources. Pull request #1699
      by Luis Sagastume.
    * Fail gracefully when attempting to redirect without a Location.
      Pull request #1711 by Samuel Giddins.
    * Update vendored Molinillo to 0.5.1. Pull request #1714 by
      Samuel Giddins.
    
    === 2.6.6 / 2016-06-22
    
    Bug fixes:
    
    * Sort installed versions to make sure we install the latest version when
      running `gem update --system`. As a one-time fix, run
      `gem update --system=2.6.6`. Pull request #1601 by David Radcliffe.
    
    === 2.6.5 / 2016-06-21
    
    Minor enhancements:
    
    * Support for unified Integer in Ruby 2.4. Pull request #1618
      by SHIBATA Hiroshi.
    * Update vendored Molinillo to 0.5.0 for performance improvements.
      Pull request #1638 by Samuel Giddins.
    
    Bug fixes:
    
    * Raise an explicit error if Signer#sign is called with no certs. Pull
      request #1605 by Daniel Berger.
    * Update `update_bundled_ca_certificates` utility script for directory
      nesting. Pull request #1583 by James Wen.
    * Fix broken symlink support in tar writer (+ fix broken test). Pull
      request #1578 by Cezary Baginski.
    * Remove extension directory before (re-)installing. Pull request #1576
      by Jeremy Hinegardner.
    * Regenerate test CA certificates with appropriate extensions. Pull
      request #1611 by rhenium.
    * Rubygems does not terminate on failed file lock when not superuser. Pull
      request #1582 by Ellen Marie Dash.
    * Fix tar headers with a 101 character name. Pull request #1612 by Paweł
      Tomulik.
    * Add Gem.platform_defaults to allow implementations to override defaults.
      Pull request #1644 by Charles Oliver Nutter.
    * Run Bundler tests on TravisCI. Pull request #1650 by Samuel Giddins.
    
    === 2.6.4 / 2016-04-26
    
    Minor enhancements:
    
    * Use Gem::Util::NULL_DEVICE instead of hard coded strings. Pull request #1588
      by Chris Charabaruk.
    * Use File.symlink on MS Windows if supported. Pull request #1418
      by Nobuyoshi Nakada.
    
    Bug fixes:
    
    * Redact uri password from error output when gem fetch fails. Pull request
      #1565 by Brian Fletcher.
    * Suppress warnings. Pull request #1594 by Nobuyoshi Nakada.
    * Escape user-supplied content served on web pages by `gem server` to avoid
      potential XSS vulnerabilities. Samuel Giddins.
    
    === 2.6.3 / 2016-04-05
    
    Minor enhancements:
    
    * Lazily calculate Gem::LoadError exception messages. Pull request #1550
      by Aaron Patterson.
    * New fastly cert. Pull request #1548 by David Radcliffe.
    * Organize and cleanup SSL certs. Pull request #1555 by James Wen.
    * [RubyGems] Make deprecation message for paths= more helpful. Pull
      request #1562 by Samuel Giddins.
    * Show default gems when using "gem list". Pull request #1570 by Luis
      Sagastume.
    
    Bug fixes:
    
    * Stub ordering should be consistent regardless of how cache is populated.
      Pull request #1552 by Aaron Patterson.
    * Handle cases when the @@stubs variable contains non-stubs. Pull request
      #1558 by Per Lundberg.
    * Fix test on Windows for inconsistent temp path. Pull request #1554 by
      Hiroshi Shirosaki.
    * Fix `Gem.find_spec_for_exe` picks oldest gem. Pull request #1566 by
      Shinichi Maeshima.
    * [Owner] Fallback to email and userid when owner email is missing. Pull
      request #1569 by Samuel Giddins.
    * [Installer] Handle nil existing executable. Pull request #1561 by Samuel
      Giddins.
    * Allow two digit version numbers in the tests. Pull request #1575 by unak.
    
    === 2.6.2 / 2016-03-12
    
    Bug fixes:
    
    * Fix wrong version of gem activation for bin stub. Pull request #1527 by
      Aaron Patterson.
    * Speed up gem activation failures. Pull request #1539 by Aaron Patterson.
    * Fix platform sorting in the resolver. Pull request #1542 by Samuel E.
      Giddins.
    * Ensure we unlock the monitor even if try_activate throws. Pull request
      #1538 by Charles Oliver Nutter.
    
    
    === 2.6.1 / 2016-02-28
    
    Bug fixes:
    
    * Ensure `default_path` and `home` are set for paths. Pull request #1513
      by Aaron Patterson.
    * Restore but deprecate support for Array values on `Gem.paths=`. Pull
      request #1514 by Aaron Patterson.
    * Fix invalid gem file preventing gem install from working. Pull request
      #1499 by Luis Sagastume.
    
    === 2.6.0 / 2016-02-26
    
    Minor enhancements:
    
    * RubyGems now defaults the `gem push` to the gem's "allowed_push_host"
      metadata setting.  Pull request #1486 by Josh Lane.
    * Update bundled Molinillo to 0.4.3. Pull request #1493 by Samuel E. Giddins.
    * Add version option to gem open command. Pull request #1483 by Hrvoje
      Šimić.
    * Feature/add silent flag. Pull request #1455 by Luis Sagastume.
    * Allow specifying gem requirements via env variables. Pull request #1472
      by Samuel E. Giddins.
    
    Bug fixes:
    
    * RubyGems now stores `gem push` credentials under the host you signed-in for.
      Pull request #1485 by Josh Lane.
    * Move `coding` location to first line. Pull request #1471 by SHIBATA
      Hiroshi.
    * [PathSupport] Handle a regexp path separator. Pull request #1469 by
      Samuel E. Giddins.
    * Clean up the PathSupport object. Pull request #1094 by Aaron Patterson.
    * Join with File::PATH_SEPARATOR in Gem.use_paths. Pull request #1476 by
      Samuel E. Giddins.
    * Handle when the gem home and gem path arent set in the config file. Pull
      request #1478 by Samuel E. Giddins.
    * Terminate TimeoutHandler. Pull request #1479 by Nobuyoshi Nakada.
    * Remove redundant cache. Pull request #1482 by Eileen M. Uchitelle.
    * Freeze `Gem::Version@segments` instance variable. Pull request #1487 by
      Ben Dean.
    * Gem cleanup is trying to uninstall gems outside GEM_HOME and reporting
      an error after it tries. Pull request #1353 by Luis Sagastume.
    * Avoid duplicated sources. Pull request #1489 by Luis Sagastume.
    * Better description for quiet flag. Pull request #1491 by Luis Sagastume.
    * Raise error if find_by_name returns with nil. Pull request #1494 by
      Zoltán Hegedüs.
    * Find_files only from loaded_gems when using gemdeps. Pull request #1277
      by Michal Papis.
    
    === 2.5.2 / 2016-01-31
    
    Bug fixes:
    
    * Fix memoization of Gem::Version#prerelease? Pull request #1125 by Matijs van
      Zuijlen.
    * Handle trailing colons in GEM_PATH, by Damien Robert.
    * Improve the Gemfile `gemspec` method, fixing #1204 and #1033. Pull request
      #1276 by Michael Papis.
    * Warn only once when a gemspec license is invalid. Pull request #1414 by Samuel
      E. Giddins.
    * Check for exact constants before using them, fixing Ruby bug #11940. Pull
      request #1438 by Nobuyoshi Nakada.
    * Fix building C extensions on Ruby 1.9.x on Windows. Pull request #1453 by Marie
      Markwell.
    * Handle symlinks containing ".." correctly. Pull request #1457 by Samuel E.
      Giddins.
    
    Minor enhancements:
    
    * Add `--no-rc` flag, which skips loading `.gemrc`. Pull request #1329 by Luis
      Sagastume.
    * Allow basic auth to be excluded from `allowed_push_host`. By Josh Lane.
    * Add `gem list --exact`, which finds gems by string match instead of regex. Pull
      request #1344 by Luis Sagastume.
    * Suggest alternatives when gem license is unknown. Pull request #1443 by Samuel
      E. Giddins.
    * Print a useful error if a binstub expects a newer version of a gem than is
      installed. Pull request #1407 by Samuel E. Giddins.
    * Allow the (supported) s3:// scheme to be used with `--source`. Pull request
      #1416 by Dave Adams.
    * Add `--[no-]post-install-message` to `install` and `update`. Pull request #1162
      by Josef Šimánek.
    * Add `--host` option to `yank`, providing symmetry with `pull`. Pull request
      #1361 by Mike Virata-Stone.
    * Update bundled Molinillo to 0.4.1. Pull request #1452 by Samuel E. Giddins.
    * Allow calling `build` without '.gemspec'. Pull request #1454 by Stephen
      Blackstone.
    * Add support for `source` option on gems in Gemfile. Pull request #1355 by
      Michael Papis.
    * Function correctly when string literals are frozen on Ruby 2.3. Pull request
      #1408 by Samuel E. Giddins.
    
    === 2.5.1 / 2015-12-10
    
    Bug fixes:
    
    * Ensure platform sorting only uses strings. Affected binary installs on Windows.
      Issue #1369 reported by Ryan Atball (among others).
      Pull request #1375 by Samuel E. Giddins.
    * Revert PR #1332. Unable to reproduce, and nil should be impossible.
    * Gem::Specification#to_fullpath now returns .rb extensions when such a file
      exists.  Pull request #1114 by y-yagi.
    * RubyGems now handles Net::HTTPFatalError instead of crashing.  Pull
      request #1314 by Samuel E. Giddins.
    * Updated bundled Molinillo to 0.4.0.  Pull request #1322, #1396 by Samuel E.
      Giddins.
    * Improved performance of spec loading by reducing likelihood of loading the
      complete specification.  Pull request #1373 by Aaron Patterson.
    * Improved caching of requirable files  Pull request #1377 by Aaron Patterson.
    * Fixed activation of gems with development dependencies.  Pull request #1388
      by Samuel E. Giddins.
    * RubyGems now uses the same Molinillo vendoring strategy as Bundler.  Pull
      request #1397 by Samuel E. Giddins.
    * Fixed documentation of Gem::Requirement.parse.  Pull request #1398 by
      Juanito Fatas.
    * RubyGems no longer warns when a prerelease gem has prerelease dependencies.
      Pull request #1399 by Samuel E. Giddins.
    * Fixed Gem::Version documentation example.  Pull request #1401 by Guilherme
      Goettems Schneider.
    * Updated documentation links to https://.  Pull request #1404 by Suriyaa
      Kudo.
    * Fixed double word typo.  Pull request #1411 by Jake Worth.
    
    
    ------------------------------------------------------------------------------
    
    RubyGems installed the following executables:
    	/usr/local/bin/gem
    
    Ruby Interactive (ri) documentation was installed. ri is kind of like man 
    pages for ruby libraries. You may access it like this:
      ri Classname
      ri Classname.class_method
      ri Classname#instance_method
    If you do not wish to install this documentation in the future, use the
    --no-document flag, or set it as the default in your ~/.gemrc file. See
    'gem help env' for details.
    
    RubyGems system software updated
    
    $ sudo gem install jekyll bundler
    Successfully installed sass-3.4.23
    Fetching: jekyll-sass-converter-1.5.0.gem (100%)
    Successfully installed jekyll-sass-converter-1.5.0
    Fetching: rb-fsevent-0.9.8.gem (100%)
    Successfully installed rb-fsevent-0.9.8
    Fetching: ffi-1.9.18.gem (100%)
    Building native extensions.  This could take a while...
    Successfully installed ffi-1.9.18
    Fetching: rb-inotify-0.9.8.gem (100%)
    Successfully installed rb-inotify-0.9.8
    Fetching: listen-3.0.8.gem (100%)
    Successfully installed listen-3.0.8
    Fetching: jekyll-watch-1.5.0.gem (100%)
    Successfully installed jekyll-watch-1.5.0
    Fetching: kramdown-1.13.2.gem (100%)
    Successfully installed kramdown-1.13.2
    Fetching: liquid-3.0.6.gem (100%)
    Successfully installed liquid-3.0.6
    Fetching: mercenary-0.3.6.gem (100%)
    Successfully installed mercenary-0.3.6
    Fetching: forwardable-extended-2.6.0.gem (100%)
    Successfully installed forwardable-extended-2.6.0
    Fetching: pathutil-0.14.0.gem (100%)
    Successfully installed pathutil-0.14.0
    Fetching: rouge-1.11.1.gem (100%)
    Successfully installed rouge-1.11.1
    Fetching: safe_yaml-1.0.4.gem (100%)
    Successfully installed safe_yaml-1.0.4
    Fetching: jekyll-3.4.3.gem (100%)
    Successfully installed jekyll-3.4.3
    Parsing documentation for sass-3.4.23
    Installing ri documentation for sass-3.4.23
    Parsing documentation for jekyll-sass-converter-1.5.0
    Installing ri documentation for jekyll-sass-converter-1.5.0
    Parsing documentation for rb-fsevent-0.9.8
    Installing ri documentation for rb-fsevent-0.9.8
    Parsing documentation for ffi-1.9.18
    Installing ri documentation for ffi-1.9.18
    Parsing documentation for rb-inotify-0.9.8
    Installing ri documentation for rb-inotify-0.9.8
    Parsing documentation for listen-3.0.8
    Installing ri documentation for listen-3.0.8
    Parsing documentation for jekyll-watch-1.5.0
    Installing ri documentation for jekyll-watch-1.5.0
    Parsing documentation for kramdown-1.13.2
    Installing ri documentation for kramdown-1.13.2
    Parsing documentation for liquid-3.0.6
    Installing ri documentation for liquid-3.0.6
    Parsing documentation for mercenary-0.3.6
    Installing ri documentation for mercenary-0.3.6
    Parsing documentation for forwardable-extended-2.6.0
    Installing ri documentation for forwardable-extended-2.6.0
    Parsing documentation for pathutil-0.14.0
    Installing ri documentation for pathutil-0.14.0
    Parsing documentation for rouge-1.11.1
    Installing ri documentation for rouge-1.11.1
    Parsing documentation for safe_yaml-1.0.4
    Installing ri documentation for safe_yaml-1.0.4
    Parsing documentation for jekyll-3.4.3
    Installing ri documentation for jekyll-3.4.3
    Done installing documentation for sass, jekyll-sass-converter, rb-fsevent, ffi, rb-inotify, listen, jekyll-watch, kramdown, liquid, mercenary, forwardable-extended, pathutil, rouge, safe_yaml, jekyll after 19 seconds
    Fetching: bundler-1.14.6.gem (100%)
    Successfully installed bundler-1.14.6
    Parsing documentation for bundler-1.14.6
    Installing ri documentation for bundler-1.14.6
    Done installing documentation for bundler after 4 seconds
    16 gems installed

    Finally, success.
    Step 2
    
    $ jekyll new admb-project.github.io
              Conflict: /home/jsibert/Projects/admb/admb-project.github.io exists and is not empty.
    
    $ jekyll new --force admb-project.github.io
    Running bundle install in /home/jsibert/Projects/admb/admb-project.github.io... 
      Bundler: Resolving dependencies...
      Bundler: Using public_suffix 2.0.5 (was 1.5.3)
      Bundler: Using colorator 1.1.0 (was 0.1)
      Bundler: Using ffi 1.9.18 (was 1.9.14)
      Bundler: Using forwardable-extended 2.6.0
      Bundler: Using sass 3.4.23 (was 3.4.22)
      Bundler: Using rb-fsevent 0.9.8 (was 0.9.7)
      Bundler: Using kramdown 1.13.2 (was 1.11.1)
      Bundler: Using liquid 3.0.6
      Bundler: Using mercenary 0.3.6
      Bundler: Using rouge 1.11.1
      Bundler: Using safe_yaml 1.0.4
      Bundler: Using bundler 1.14.6
      Bundler: Using addressable 2.5.1 (was 2.4.0)
      Bundler: Using rb-inotify 0.9.8 (was 0.9.7)
      Bundler: Using pathutil 0.14.0
      Bundler: Using jekyll-sass-converter 1.5.0 (was 1.3.0)
      Bundler: Using listen 3.0.8 (was 3.0.6)
      Bundler: Using jekyll-watch 1.5.0
      Bundler: Using jekyll 3.4.3 (was 3.1.6)
      Bundler: Using jekyll-feed 0.9.2 (was 0.5.1)
      Bundler: Using minima 2.1.1
      Bundler: Bundle complete! 4 Gemfile dependencies, 21 gems now installed.
      Bundler: Use `bundle show [gemname]` to see where a bundled gem is installed.
    New jekyll site installed in /home/jsibert/Projects/admb/admb-project.github.io.
    
    No issues apparently.
    Step 3
    $ cd admb-project.github.io/

    Step 4
    $ bundle exec jekyll serve
    Configuration file: /home/jsibert/Projects/admb/admb-project.github.io/_config.yml
    Configuration file: /home/jsibert/Projects/admb/admb-project.github.io/_config.yml
                Source: /home/jsibert/Projects/admb/admb-project.github.io
           Destination: /home/jsibert/Projects/admb/admb-project.github.io/_site
     Incremental build: disabled. Enable with --incremental
          Generating... 
    Error reading file /home/jsibert/Projects/admb/admb-project.github.io/courses/previous/september-2014/index.md: (<unknown>): mapping values are not allowed in this context at line 3 column 16 
                        done in 2.965 seconds.
     Auto-regeneration: enabled for '/home/jsibert/Projects/admb/admb-project.github.io'
    Configuration file: /home/jsibert/Projects/admb/admb-project.github.io/_config.yml
        Server address: http://127.0.0.1:4000/
      Server running... press ctrl-c to stop.
    
     Step 5. copy and paste http://127.0.0.1:4000/ into your browser address bar
    
