## Release Notes and Downloads
https://github.com/goldmansachs/gs-collections/tags

## Documentation
* See what we do at the [Goldman Sachs Engineering site](http://www.goldmansachs.com/what-we-do/engineering).
* [Javadoc](http://www.goldmansachs.com/gs-collections/javadoc/6.1.0/index.html)
* [StackOverflow](http://stackoverflow.com/questions/tagged/gs-collections)
* [GS Collections User Reference Guide 5.0.0](http://www.goldmansachs.com/gs-collections/documents/GS Collections Reference Guide 5.0.0.pdf)
* [GS Collections Training Session and Kata 5.0.0](http://www.goldmansachs.com/gs-collections/documents/GS Collections Training Session and Kata 5.0.0.pdf)

## Presentations
### 2015
* Hiroshi Ito presented at JJUG CCC 2015 Spring on GS Collections and Java 8. [[slides (in Japanese)](http://www.goldmansachs.com/gs-collections/presentations/2015-04-11_JJUG_CCC.pdf)]
* Hiroshi Ito presented at Java Day Tokyo 2015 on How Goldman Sachs works with Java. [[video (in Japanese)](https://youtu.be/e8FSqJv1htU)] [[slides  (in Japanese)](http://www.goldmansachs.com/gs-collections/presentations/2015-04-08_JavaDayTokyo.pdf)]
* Craig Motlin presented at Scala Days San Francisco 2015 on Scala Collections Performance. [[slides](http://www.goldmansachs.com/gs-collections/presentations/2015-03-17 Scala Days 2015 - Scala Collections Performance.pptx)]

### 2014
* Donald Raab and Craig Motlin presented at JavaOne 2014 on GS Collections and Java 8. [[slides](http://www.goldmansachs.com/gs-collections/presentations/2014-09-29_JavaOne_GSC.pptx)]
* Craig Motlin presented at QCon New York 2014 on the performance of the parallel-lazy APIs in Java 8, Scala, and GS Collections. [[video and slides](http://www.infoq.com/presentations/java-streams-scala-parallel-collections)]
* Craig Motlin was interviewed on InfoQ about the Origins and Benefits of GS Collections. [[video](http://www.infoq.com/interviews/motlin-GS-collections)]
* Donald Raab presented on new features of Java 8 and how they work with GS Collections to the New York Java User Group in May 2014. [[slides](http://www.goldmansachs.com/gs-collections/presentations/2014_05_19_NY_Java_User_Group.pdf)]

### 2013
* Vladimir Zakharov shared memory usage comparisons between collections frameworks with the JSR 335 expert group [[slides](http://www.goldmansachs.com/gs-collections/presentations/GSC_Memory_Tests.pdf)]
* Donald Raab presented at the Java Users Group on Java 8 lambda support in GS Collections.
[[slides](http://www.goldmansachs.com/gs-collections/presentations/NYJUG_March_18_2013_GSCollections.pdf)]
* Donald Raab was interviewed by JClarity for their Stalwarts in Tech series. [[article](http://www.jclarity.com/2013/11/26/stalwarts-in-tech-an-interview-with-donald-raab-gs-collections-lead/)]

### 2012
* Mohammad Rezaei presented at QCon New York 2012 on Fine Grained Coordinated Parallelism in a Real World Application [[video](http://www.infoq.com/presentations/Fine-Grained-Parallelism)] [[speaker info](http://qconnewyork.com/2012/qcon-nyc-2012/speaker/Mohammad%2BRezaei.html)] [[slides](http://qconnewyork.com/2012/dl/qcon-newyork-2012/slides/MohammadRezaei-Fine%20Grained%20Coordinated%20Parallelism.pdf)]
* Donald Raab chaired a workshop at the 2012 JVM Language Summit on Java Collections Framework design. [[info](http://wiki.jvmlangsummit.com/Java_Collections_Framework_Design)] [[slides](http://wiki.jvmlangsummit.com/images/c/c2/Raab_Collections_Design.pdf)]


## Articles
* Donald Raab wrote a two-part article on GS Collections by Example. [[Part 1](http://www.infoq.com/articles/GS-Collections-by-Example-1)] [[Part 2](http://www.infoq.com/articles/GS-Collections-by-Example-2)] [[Part 1 - Japanese](http://www.infoq.com/jp/articles/GS-Collections-by-Example-1)] [[Part 2 - Japanese](http://www.infoq.com/jp/articles/GS-Collections-by-Example-2)] [[Part 1 - Chinese](http://www.infoq.com/cn/articles/gs-collections-examples-tutorial-part1)]
* Donald Raab and John Weir were interviewed by Java Magazine about Java 8 and their JCP work. [[article](http://www.oraclejavamagazine-digital.com/javamagazine/march_april_2014?sub_id=D6nCjwsqA1CBL#pg24)]
* Donald Raab was interviewed by jClarity as part of the Stalwarts in Tech series. [[interview](http://www.jclarity.com/2013/11/26/stalwarts-in-tech-an-interview-with-donald-raab-gs-collections-lead/)]

## Acquiring GS Collections

### Download

[Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cgs-collections)

### Maven
```xml
<dependency>
  <groupId>com.goldmansachs</groupId>
  <artifactId>gs-collections-api</artifactId>
  <version>6.1.0</version>
</dependency>

<dependency>
  <groupId>com.goldmansachs</groupId>
  <artifactId>gs-collections</artifactId>
  <version>6.1.0</version>
</dependency>

<dependency>
  <groupId>com.goldmansachs</groupId>
  <artifactId>gs-collections-testutils</artifactId>
  <version>6.1.0</version>
  <scope>test</scope>
</dependency>

<dependency>
  <groupId>com.goldmansachs</groupId>
  <artifactId>gs-collections-forkjoin</artifactId>
  <version>6.1.0</version>
</dependency>
```

### Ivy

```xml
<dependency org="com.goldmansachs" name="gs-collections-api" rev="6.1.0" />
<dependency org="com.goldmansachs" name="gs-collections" rev="6.1.0" />
<dependency org="com.goldmansachs" name="gs-collections-testutils" rev="6.1.0" />
<dependency org="com.goldmansachs" name="gs-collections-forkjoin" rev="6.1.0"/>
```
