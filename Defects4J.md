## How to use JDCallgraph with Defects4J:

1. Download and setup Defects4J: [Setup Instructions](https://github.com/rjust/defects4j#getting-started)
2. Edit the file `defects4j/framework/projects/defects4j.build.xml`:
* Change line _102_ from `<junit printsummary="yes" haltonfailure="no" haltonerror="no" fork="no" showOutput="true">` to `<junit printsummary="yes" haltonfailure="no" haltonerror="no" fork="yes" forkmode="once" showOutput="true">`
* Add next line _103_:
`<jvmarg value="-javaagent:/path/to/jdcallgraph-0.2-agent.jar=/path/to/config.ini" />`
3. Run it:
* `defects4j checkout -p Lang -v 1b -w /tmp/Lang1b`
* `defects4j compile -w /tmp/Lang1b`
* `defects4j test -w /tmp/Lang1b`
4. JDCallgraph writes it results to `/tmp/Lang1b/cg/*` by default.