Welcome to the ProjectPA wiki!

To use the data model just create the variable you want and then use the corresponding class, for example if you want to use a DataClass then use JsonObject like this:

enum class StudentType{
    BACHELOR,
    MASTER,
    DOCTORATE,

}

data class Student(val studentName: String, val number: Number, val studentType: StudentType)

val jObj = JsonObject(Student("Francisco", 12345, StudentType.MASTER), "Student")

The string "Student" is the name that will be displayed in the serialization to json. Using the example above it would be:
{\n
	"name":"Student",\n
	"children":
	[
		{
			"name":"number",
			"value":12345
		},
		{
			"name":"studentName",
			"value":"Francisco"
		},
		{
			"name":"studentType",
			"value":"MASTER"
		}
	]
}

This serialization can be done through the use of the SerializeVisitor.

There is also a SearchNameVisitor that can be used to get all objects with the name given in the constructor.

Finally there are some custom annotations that can be used, @Ignore and @Id. The first one is meant for ignoring a certain property
when building the Json class, @Id can be used to pass a different name to a certain property. An example below:

data class Student(@Ignore val studentName: String, @Id("studentNumber") val number: Number, val studentType: StudentType)

{
	"name":"Student",
	"children":
	[
		{
			"name":"studentNumber",
			"value":12345
		},
		{
			"name":"studentType",
			"value":"MASTER"
		}
	]
}

As we can see the studentName was ignored and the number changed to studentNumber 