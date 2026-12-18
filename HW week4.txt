using System;

/// <summary>Delegate called when a valid mark is added.</summary>
/// <param name="msg">Message to send to subscribers.</param>
public delegate void MarkHandler(string msg);

/// <summary>Holds a course code and its credits.</summary>
public struct CourseCode
{
    /// <summary>Course code.</summary>
    public string Code;
    /// <summary>Course credits.</summary>
    public int Credits;
}

/// <summary>Abstract base class.</summary>
public abstract class Person
{
    /// <summary>Person name.</summary>
    public string Name;
    /// <summary>Protected field.</summary>
    protected int id;

    /// <summary>Creates a Person.</summary>
    /// <param name="name">Name.</param>
    /// <param name="id">Id.</param>
    public Person(string name, int id)
    {
        Name = name;
        this.id = id;
    }

    /// <summary>Prints person info.</summary>
    public abstract void Describe();
}

/// <summary>Student with a validated mark.</summary>
public class Student : Person
{
    private int _mark;

    /// <summary>Raised once per valid mark.</summary>
    public event MarkHandler OnMarkAdded;

    /// <summary>Student course.</summary>
    public CourseCode Course;

    /// <summary>Mark between 0 and 100.</summary>
    public int Mark
    {
        get { return _mark; }
        set
        {
            if (value < 0 || value > 100) return;
            _mark = value;
            OnMarkAdded?.Invoke(Name + " got " + _mark);
        }
    }

    /// <summary>Creates a Student.</summary>
    /// <param name="name">Name.</param>
    /// <param name="id">Id.</param>
    public Student(string name, int id) : base(name, id) { }

    /// <summary>Prints name and mark.</summary>
    public override void Describe()
    {
        Console.WriteLine(Name + " - Mark: " + Mark);
    }
}

/// <summary>Entry point.</summary>
public class Program
{
    /// <summary>Runs the app.</summary>
    public static void Main()
    {
        Student s1 = new Student("Ahmed", 1);
        Student s2 = new Student("Nagham", 2);
        s1.Course = new CourseCode { Code = "CPE317", Credits = 3 };

        s1.OnMarkAdded += Console.WriteLine;
        s2.OnMarkAdded += Console.WriteLine;

        s1.Mark = 85;
        s2.Mark = 92;

        s1.Describe();
        s2.Describe();
    }
}
