## Install JVM 1.7

### on OS X

Run the following commands in a terminal.
* type `java -version` to your terminal to get your Java version
* install JRE from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) if you have not yet installed version 1.7
* you may like to install the full Java Developer Kit (JDK) instead of trimmed the Java Runtime Environment (JRE)
* add JAVA_HOME to your ~/.bash_profile using this one-liner:
  `echo export JAVA_HOME=\"/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home\" >> ~/.bash_profile && source ~/.bash_profile`
* now `java -version` should return sth. like "java version 1.7.0_51"

acknowledges to [http://stackoverflow.com/a/19582689/2546818](http://stackoverflow.com/a/19582689/2546818)