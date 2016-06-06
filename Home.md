Usage:

Put in CI tool like Jenkins or other scheduler this:

On UNIX:

    export JAVA_TOOL_OPTIONS='-Dfreecycle.email.user=youremail@exampled.com -Dfreecycle.email.server=emailserver '
    JAVA_TOOL_OPTIONS=$JAVA_TOOL_OPTIONS'-Dfreecycle.email.server.type=imap -Dfreecycle.email.password=emailpassword '
    JAVA_TOOL_OPTIONS=$JAVA_TOOL_OPTIONS'-Dfreecycle.email.port=465 -Dfreecycle.email.from.email=fromemail@example.com '
    JAVA_TOOL_OPTIONS=$JAVA_TOOL_OPTIONS'-Dfreecycle.email.from.name=FreecycleItemFinder -Dfreecycle.email.to=recipient@email.com '
    JAVA_TOOL_OPTIONS=$JAVA_TOOL_OPTIONS'-Dfreecycle.search.terms="sofa","bed" -Dfreecycle.search.interval=5 '
    JAVA_TOOL_OPTIONS=$JAVA_TOOL_OPTIONS'-Dfreecycle.search.groups=kingston,elmbridge,richmond,wandsworth,merton,hammersmith,ealing,lambeth,epsom '
    JAVA_TOOL_OPTIONS=$JAVA_TOOL_OPTIONS'-Dfreecycle.search.period=7 -Dfreecycle.search.limit=10'

    java -jar freecycle-item-finder-1.0.1-SNAPSHOT-jar-with-dependencies.jar \

On Windows:

    set JAVA_TOOL_OPTIONS=-Dfreecycle.email.user=bookkeeper@leonarduk.com ^
    -Dfreecycle.email.user=youremail@exampled.com ^
    -Dfreecycle.email.server=emailserver ^
    -Dfreecycle.email.server.type=imap ^
    -Dfreecycle.email.password=emailpassword ^
    -Dfreecycle.email.port=465 ^
    -Dfreecycle.email.from.email=fromemail@example.com ^
    -Dfreecycle.email.from.name=FreecycleItemFinder ^
    -Dfreecycle.email.to=recipient@email.com ^
    -Dfreecycle.search.terms="sofa","bed" ^
    -Dfreecycle.search.interval=5 ^
    -Dfreecycle.search.groups=kingston,elmbridge,richmond,wandsworth,merton,hammersmith,ealing,lambeth,epsom ^
    -Dfreecycle.search.period=7 ^
    -Dfreecycle.search.limit=10

    java -jar freecycle-item-finder-1.0.1-SNAPSHOT-jar-with-dependencies.jar 
