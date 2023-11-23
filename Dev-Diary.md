## 2023-11-21

- Ran into issues with processing JSP files for a couple hours. Navigating to jsp pages that used JSTL core lib <taglib> would trigger server errors like `java.lang.ClassNotFoundException: javax.servlet.jsp.tagext.TagLibraryValidator`. To fix it, refer to the explanations here [JSTL dependency issues](https://stackoverflow.com/questions/4928271/how-to-install-jstl-it-fails-with-the-absolute-uri-cannot-be-resolved-or-java/4928309#4928309). Basically, with Tomcat 10.1.x, I must make sure im using the correct url for the jsp <taglib>, and add the JSP 3.0 dependencies for jstl-api + jstl. Then, a repackage/install, and even reload of maven project, fixes the issue.

## 2023-11-12

- Starting the quiz app, configuring using a new template (Spring initalizer), where I ticked the Spring Web dependency. Other dependencies are manually added through the pom.xml (using the reference), and I just rebuild/package. lombok is really useful, spring-boot-starter-tomcat with tomcat-embed-jasper are both really useful (both arent needed unless i want to deploy in separate tomcat container not embedded), and the jasper helps with processing JSP. There's the jstl dependency for its syntax and mysql-connector-java as the driver to connect locally. The spring-boot-starter-data-jdbc helps with row mapping and setting up configs to keep my DAOs cleaner.
- With JSP "partials", it seems like it's not a 1:1 copy the code into the other templates. Even with duplicate html/head/title/body tags, it kind of knows where to place the contents.
- ${} vs request.getAttribute, is a matter of using scriptlets with Java code (discouraged) versus population from the controllers.
- For now, not used to not being able to have a FK reference to a "list of entities", where instead i just need that reference to have a pointer back to the parent entity. Then do 2 separate queries to populate the lists.

## 2023-10-16

- Having issues with setting up Tomcat with IntelliJ. It required Jakarta EE 9.1 instead of EE9, which required a minimum Java SDK of 11, not 8. I installed amazon corretto instead, and it allowed me to create a basic web app. The new issue is that I can't run the tomcat server locally. I dont think it's configuration related, for now it's due to lack of permissions, like so: `Cannot run program "/Users/.../catalina.sh" (in directory "/Users/.../bin"): error=13, Permission denied`. It was fixed by adding execution permissions via `chmod +x /Users/.../catalina.sh`.
- Having issues after installing and configuring Java11 amazon coretto sdk. I just needed to allow maven imports/loading, which gave me color syntax and intellisense. Switching to java sdk 21 from oracle opensdk. Deleted amazon coretto, restarted the whole project, now the servlet is being initialized, all using webservlet annotations.

## 2023-10-13

- Downloading [apache tomcat](https://tomcat.apache.org/download-10.cgi) and [verifying keys](https://www.apache.org/info/verification.html). Downloaded binary core zip, pga, and sha512. Then I needed to install the GNU tool suite to access `gpg` terminal commands. 
- First, verify signature (extension `.asc`) via `gpg --verify apache-tomcat-10.0.27.zip.asc apache-tomcat-10.0.27.zip`. One time, this imported the public key for me automatically, but said the key is not certified with a trusted signature. 
  - Alternatively, if it does not find a public key, use `gpg --keyserver pgpkeys.mit.edu --recv-key somePublicKey`, where somePublicKey comes from the beginning of the `KEYS.txt` file. Right above the key owner's name and uid, should be a line with `pub   4096R/2F6059E7 2009-09-18`, which in this case, `2F6059E7` is the key.
- We then confirm that this public key was created by the actual owner. Use `gpg --fingerprint keyName` and check the fingerprint output to verify the creator. This checks the fingerprint for the public key we imported into our GPG keyring. Looking at the hex representation, it should match exactly what is listed on the website in their `KEYS.txt` towards the top.
- Next we compute the checksum of the downloaded binary file, using `shasum -a 512 apache-tomcat-10.0.27.zip`. It should have the exact same output as the `apache-tomcat-10.0.27.zip.sha512` file we downloaded, which can be checked via `cat`. We can use bash scripts to compare them, like `diff  <(echo "$string1" ) <(echo "$string2")`, as explained [here](https://stackoverflow.com/questions/454427/string-difference-in-bash).

## 2023-10-02

- When creating lazy singletons, the instance field is volatile, preventing thread-local caching and thus allowing many threads to see the correct initialized instance. The getter checks for null, but also uses the `synchronized (LazySingleton.class)` block to check and instantiate it. 
- Enum singletons are really easy to create and deal with??? Feels more natural than the others.

## 2023-10-01

- Dividing two integers will result in an integer, even if stored in doubles and floats
- Group multiple exception handlings using pipe operator
- Using try-finally to handle stream read/write and closing on success/error

## 2023-09-29

- Create directories, mark them as source root, inside them create packages, so any classes we create are namespaced to it
- On creating a class, add final private fields unless you know they'll be modified, then do getter/setters. Override equals/hashcode because you dont wanna use the default equals (ref equality) when operating via Lists, Arrays, etc. and stream API. The equals overriding implementation can involve checking referential equality, if the obj is null, is the getClass matching, and finally casting it to check individual properties.
  - For hashCode, can call `Objects.hash(field1, field2,...)`
- When working with stream API, its nice to use `Arrays.asList(a1, a2...)` and map elements in the list to what you want to operate on. That way, reducing or doing other operations will result in the same type (cannot reduce list of employees to a number like JS). This is also where we can make use of method references to pass into these stream APIs. We can do cool things with `Collectors.toMap()`, toArray, ...
- Working with Optionals means if you call findAny or findFirst, you'll need to check its presence via `isPresent()` and `get()`, or do conditionals with `ifPresent()`.
- Reducing is kinda weird, not as flexible as JS. For concatenating all the strings from a list of objects, I had to map em to strings (should have getter and use method refernece but w/e) and then collect into a list to using `.collect(Collectors.joining("delimiter")`

## 2023-09-12

- Working with Java collections, using priority queue methods `offer` and `poll`. It implements `Comparator` interface? So constructor requires a comparator, and I pass in lambda expressions. Again, working with collections means it should contain objects as elements, not primitives. 
- Referring to GPT, I can take advantage of priority queue's natural ordering (default is prioritize minimum values) and the built-in `Comparator`, which can create one that reverses the natural order. I don't need to create my own class and methods, just use the built in `add` & `poll`. `add` throws an `IllegalStateException` if the queue is bounded and full, whereas offer just returns `false`. Queues are not bounded by default, you need to specify a first integer argument for the constructor to do so.
- Wasn't sure what it means to implement a generic `HashMap`, and how hash codes were concretely connected to bucket slots. GPT helped me # realize I should understand that HashMaps are implemented via "buckets", which are arrays of linked lists. Each node in the list has a key-value pair and next pointer. For hash maps to insert a new key-value pair, it uses `hashCode()` of the key (either built in or custom class) to determine which bucket to store it in. Then it will iterate through the linked list to either update the existing node value or append it to the end. With a great hashCode implementation, we avoid collisions where the key indexes into the same bucket. Extra info: the hash is a 32-bit signed integer, and we modulo it with the hash map capacity to find the right index.