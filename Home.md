Usage:

Put in CI tool like Jenkins or other scheduler this:

On UNIX:

    JAR=freecycle-item-finder-1.0.1-SNAPSHOT-jar-with-dependencies.jar
    cd /var/lib/jenkins/workspace/freecycle-item-finder
    java -jar target/$JAR \
    -Dfreecycle.email.user=youremail@exampled.com \
    -Dfreecycle.email.server=emailserver \
    -Dfreecycle.email.server.type=imap \
    -Dfreecycle.email.password=emailpassword \
    -Dfreecycle.email.port=465 \
    -Dfreecycle.email.from.email=fromemail@example.com \
    -Dfreecycle.email.from.name=FreecycleItemFinder \
    -Dfreecycle.email.to=recipient@email.com \
    -Dfreecycle.search.terms="sofa","bed" \
    -Dfreecycle.search.interval=5 \
    -Dfreecycle.search.groups=kingston,elmbridge,richmond,wandsworth,merton,hammersmith,ealing,lambeth,epsom \
    -Dfreecycle.search.period=7 \
    -Dfreecycle.search.limit=10

On Windows:

    JAR=freecycle-item-finder-1.0.1-SNAPSHOT-jar-with-dependencies.jar
    cd /var/lib/jenkins/workspace/freecycle-item-finder
    java -jar target/$JAR ^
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