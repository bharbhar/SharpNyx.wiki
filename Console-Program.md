# SharpNyxConsole

Here's a sample console program absorbing the Telnyx.SharpNyx package and sending a message. This program should return False + API error message.

This program should compile in .Net Core 2.1 as well as classic .Net 4.0 and above.

```csharp
using System;
using Telnyx.SharpNyx;

namespace SharpNyxConsole
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello SharpNyx! Enter your Body.");

            string body = Console.ReadLine();

            MessagingAPIClient mac = new MessagingAPIClient("V7XI3KGBJ3FrwIxTKq6zwIN1");

            mac.SendSMSAsync(new SMS("+16508976777", "+16506003337", body)).Wait();

            Console.WriteLine(mac.ResponseMessage);

            Console.ReadLine();
        }
    }
}