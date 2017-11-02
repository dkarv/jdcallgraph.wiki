## How to use JDCallgraph with Defects4J:

1. Download and setup Defects4J: [Setup Instructions](https://github.com/rjust/defects4j#getting-started)
2. Edit the file `defects4j/framework/projects/defects4j.build.xml`:
* Change line _102_ from

`<junit printsummary="yes" haltonfailure="no" haltonerror="no" fork="no" showOutput="true">` 

to

`<junit printsummary="yes" haltonfailure="no" haltonerror="no" fork="yes" forkmode="once" showOutput="true">`
* Add next line _103_:
`<jvmarg value="-javaagent:/path/to/jdcallgraph-0.2-agent.jar" />`

You can configure JDCallgraph by appending the path to a config file. Just change line _103_ to
`<jvmarg value="-javaagent:/path/to/jdcallgraph-0.2-agent.jar=/path/to/config.ini" />`