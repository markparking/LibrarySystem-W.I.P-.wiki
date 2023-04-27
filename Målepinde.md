# Her beviser jeg at jeg har gennemført de forskellige læringsmål

#### målpinde:

1. Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP konceptet. 
```
public class DataHandler
{
    public DataHandler(string connectionString)
    {
        //...
    }

    public void AddData(string bookTitle, int authorID, int publishYear, string genre, bool borrowed, string authorName)
    {
        //...
    }

    public void DeleteData(string bookTitle, int authorID, int publishYear, string genre, bool borrowed)
    {
        //...
    }

    public List<DataItem> GetData()
    {
        //...
    }

    //...
}

public class DataItem
{
    public string BookTitle { get; set; }
    public int Author_ID { get; set; }
    public int PublishYear { get; set; }
    public string Genre { get; set; }
    public bool Borrowed { get; set; }
    public string AuthorName { get; set; }
}

``` 


2. Eleven har en grundlæggende viden om det valgte programmeringssprog/framework. 
```
@using System.Data.SqlClient
@using LibrarySystem.Shared
@using static LibrarySystem.Shared.DataHandler;

```
1. Eleven kan definere og designe egne klasser. 
```
public class DataItem
{
    public string BookTitle { get; set; }
    public int Author_ID { get; set; }
    public int PublishYear { get; set; }
    public string Genre { get; set; }
    public bool Borrowed { get; set; }
    public string AuthorName { get; set; }
}

```
2. Eleven kan erklære og instantiere objekter. 
```
var dataHandler = new DataHandler("Server=192.168.23.211,1433;Database=BiblotekDB;User ID=mark;Password=Passw0rd;");

```
3. Eleven kan redegøre for typer af collections og kan udpege hensigtsmæssigt i forhold til et behov. 
```
private List<DataItem> DataItems { get; set; }

```
4. Eleven kan anvende en given kodestandard for det pågældende sprog. 

5. Eleven kan håndtere "exception handling". 15-07-2017 og fremefter
```
private void DeleteData(string BookTitle, int Author_ID, int PublishYear, string Genre, bool Borrowed)
{
    var dataHandler = new DataHandler("Server=192.168.23.211,1433;Database=BiblotekDB;User ID=mark;Password=Passw0rd;");
    try
    {
        dataHandler.DeleteData(BookTitle, Author_ID, PublishYear, Genre, Borrowed);
        DataItems = GetData();
        StateHasChanged();
    }
    catch (SqlException ex)
    {
        // Handle exception
    }
}

```
6. Eleven kan redegøre for OOP konceptet såsom indkapsling, polymorfi og arv. 
```
public class DataHandler
{
    //...
    public List<DataItem> GetData()
    {
        //...
    }
    //...
}

public class DataItem
{
   

```
8. Eleven kan udarbejde en applikation som gør brug af OOP konceptet. 
```
See project.
```
9. Eleven kan implementere abstrakte klasser og metoder.
```
using System;

abstract class Animal
{
    public abstract void MakeSound();
}

class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Woof!");
    }
}

class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Meow!");
    }
}

class Program
{
    static void Main(string[] args)
    {
        Animal[] animals = new Animal[2];
        animals[0] = new Dog();
        animals[1] = new Cat();

        foreach (Animal animal in animals)
        {
            animal.MakeSound();
        }

        Console.ReadKey();
    }
}

```
10. Eleven kan anvende og bruge Git undervejs i opgaven.
```
My git bash command list

cd /mappe

git init

git add --all

git remote add master /githublink

git commit -m "commit message"

git push master

```
1. Eleven kan sammekoble opgaven med en SQL server.
```
Connectionstring:

var dataHandler = new DataHandler("Server=192.168.23.211,1433;Database=BiblotekDB;UserID=mark;Password=Passw0rd;");
```