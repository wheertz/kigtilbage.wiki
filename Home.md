Welcome to the kigtilbage wiki!



using HelloWorld.HelloWorld;
using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            // user input hvor de skal skrive et navn
            Console.Write("Indtast et navn: ");
            // tager det du har skrevet ved navn og giver det til variablen "userInput"
            string userInput = Console.ReadLine();

            // laver en instans af classen "name" ved hjælp af brugerns input
            name brugerNavn = new name(userInput);

            // beregner antal tegn indtastet ved hjælp af metoden
            int længde = brugerNavn.Lcount();

            // her bliver resultat skrevet, hvilket antal tegn indtastet
            Console.WriteLine($"Længden af indtastningen: {længde}");
        }
    }

    
    namespace HelloWorld
    {

        // har lavet en "public class" med som navn "name", som bliver brugt under Main
        public class name
        {
            private string _input;

            // constructor for klassen "name" som modtager indtastningen
            public name(string input)
            {
                _input = input;
            }

            // metoden om udregner indtastlængden og giver den til programmer på linje 19
            public int Lcount()
            {
                return _input.Length;
            }
        }
    }
}
