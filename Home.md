Welcome to the DaggerTwo wiki!

# **Dagger 2 ( Annotation summary) :** 
1. _@Module_ : Used on classes which contains methods annotated with _@Provides_.

2. _@Provides_ : Can be used on methods in classes annotated with _@Module_ and is used for methods which provides objects for dependencies injection.

3. _@Singleton_ : Single instance of this provided object is created and shared.

4. _@Component_ : Used on an interface. This interface is used by Dagger 2 to generate code which uses the modules to fulfill the requested dependencies.




# **Extras : **
 ->> **Mutable & Immutable Objects in Java** : Mutable  objects have fields that can be changed but immutable objects have no fields that can be changed after the object is created. Ex: 

`class Mutable{`
  `private int value;`

  `public Mutable(int value) {`
     `this.value = value;`
  `}`

  `getter and setter for value`
`}`

`class Immutable {`
  `private final int value;`

  `public Immutable(int value) {`
     `this.value = value;`
  `}`

  `only getter`
`}`


# References : 
1. https://blog.mindorks.com/introduction-to-dagger-2-using-dependency-injection-in-android-part-1-223289c2a01b
2. https://medium.com/@iammert/new-android-injector-with-dagger-2-part-1-8baa60152abe
3. https://www.raywenderlich.com/146804/dependency-injection-dagger-2
4. https://google.github.io/dagger/users-guide
5. [What is DI](https://www.techyourchance.com/dependency-injection-android/)
6. https://medium.com/@iammert/annotation-processing-dont-repeat-yourself-generate-your-code-8425e60c6657
