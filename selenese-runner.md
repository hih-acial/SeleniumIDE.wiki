java -jar selenese-runner.jar --driver chrome --chromedriver D:/Formation/Selenium/chromedriver.exe  --set-speed 100 --screenshot-all D:/Formation/Selenium/IDE/Report --baseurl http://labacial/ --html-result D:/Formation/Selenium/IDE/Report D:/Formation/Selenium/IDE/Scenario/Sce_OrangeHRM.html

# Selenese Runner 3.8.0 (with Selenium 3.5.3)

Selenese script interpreter implemented by Java.

Usage: java -jar selenese-runner.jar <option> ... <test-case|test-suite> ...

 --config (-c) <file>                   : load option information from file.
 --driver (-d) <driver>                 : firefox (default) | chrome | ie |
                                          safari | htmlunit | phantomjs |
                                          remote | appium | FQCN-of-WebDriverFac
                                          tory
 --profile (-p) <name>                  : profile name (Firefox only *1)
 --profile-dir (-P) <dir>               : profile directory (Firefox only *1)
 --chrome-experimental-options <file>   : path to json file specify
                                          experimental options for chrome
                                          (Chrome only *1)
 --chrome-extension <file>              : chrome extension file (multiple,
                                          Chrome only *1)
 --proxy <proxy>                        : proxy host and port (HOST:PORT)
                                          (excepting IE)
 --proxy-user <user>                    : proxy username (HtmlUnit only *2)
 --proxy-password <password>            : proxy password (HtmlUnit only *2)
 --no-proxy <hosts>                     : no-proxy hosts
 --cli-args <arg>                       : add command line arguments at
                                          starting up driver (multiple)
 --remote-url <url>                     : Remote test runner URL (Remote only)
 --remote-platform <platform>           : Desired remote platform (Remote only)
 --remote-browser <browser>             : Desired remote browser (Remote only)
 --remote-version <browser-version>     : Desired remote browser version
                                          (Remote only)
 --highlight (-H)                       : highlight locator always.
 --interactive (-i)                     : interactive mode.
 --screenshot-dir (-s) <dir>            : override captureEntirePageScreenshot
                                          directory.
 --screenshot-all (-S) <dir>            : take screenshot at all commands to
                                          specified directory.
 --screenshot-on-fail <dir>             : take screenshot on fail commands to
                                          specified directory.
 --ignore-screenshot-command            : ignore captureEntirePageScreenshot
                                          command.
 --baseurl (-b) <baseURL>               : override base URL set in selenese.
 --firefox <path>                       : path to 'firefox' binary. (implies
                                          '--driver firefox')
 --geckodriver <path>                   : path to 'geckodriver' binary.
                                          (implies '--driver firefox')
 --chromedriver <path>                  : path to 'chromedriver' binary.
                                          (implies '--driver chrome')
 --iedriver <path>                      : path to 'IEDriverServer' binary.
                                          (implies '--driver ie')
 --phantomjs <path>                     : path to 'phantomjs' binary. (implies
                                          '--driver phantomjs')
 --xml-result <dir>                     : output XML JUnit results to specified
                                          directory.
 --html-result <dir>                    : output HTML results to specified
                                          directory.
 --timeout (-t) <timeout>               : set timeout (ms) for waiting.
                                          (default: 30000 ms)
 --set-speed <speed>                    : same as executing setSpeed(ms)
                                          command first.
 --height <height>                      : set initial height. (excluding mobile)
 --width <width>                        : set initial width. (excluding mobile)
 --define (-D) <key>[:<type>][+]=<value : define parameters for capabilities.
 >                                        <type> is a value type: str
                                          (default), int or bool (multiple)
 --var (-V) <var-name>=<json-value>     : set JSON value to variable with a
                                          specified name. (multiple)
 --rollup <file>                        : define rollup rule by JavaScript.
                                          (multiple)
 --cookie-filter <+RE|-RE>              : filter cookies to log by RE matching
                                          the name. ("+" is passing, "-" is
                                          ignoring)
 --command-factory <FQCN>               : register user defined command
                                          factory. (See Note *3)
 --no-exit                              : don't call System.exit at end.
 --strict-exit-code                     : return strict exit code, reflected by
                                          selenese command results at end. (See
                                          Note *4)
 --max-time <max-time>                  : Maximum time in seconds that you
                                          allow the entire operation to take.
 --help (-h)                            : show this message.

[Note]
*1 It is available if using "--driver remote --remote-browser firefox".

*2 If you want to use basic and/or proxy authentication on Firefox, then
   create new profile, install AutoAuth plugin, configure all settings, access
   test site with the profile, and specify the profile by --profile option.

*3 Use "java -cp ...;selenese-runner.jar Main --command-factory ...". 
   Because "java" command ignores all class path settings, when using "-jar"
   option.

*4 The list of strict exit code is follows:
   - 0: SUCCESS
   - 2: WARNING
   - 3: FAILURE
   - 4: ERROR
   - 5: UNEXECUTED
   - 6: MAX_TIME_EXCEEDED
