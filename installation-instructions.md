# Install JVM 1.7

## os x

Run the following commands in a terminal.
* if `java -version` returns not version 1.7 (sth. like "java version 1.7.0_51"), install JRE from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) - you may also install the full Java Developer Kit (JDK) instead of trimmed the Java Runtime Environment (JRE)
* add JAVA_HOME to your ~/.bash_profile usind this one-liner: `echo export JAVA_HOME=\"/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home\" >> ~/.bash_profile && source ~/.bash_profile`
* now `java -version` should return sth. like "java version 1.7.0_51"
acknowledges to [http://stackoverflow.com/a/19582689/2546818](http://stackoverflow.com/a/19582689/2546818)