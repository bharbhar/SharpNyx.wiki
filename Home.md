Welcome to the SharpNyx wiki!

SharpNyx is a c# interface library for Telnyx. SharpNyx is targeted for the .Net Core stack, but should be usable as a dll in standard .Net programs.

SharpNyx requires Newtonsoft and runs on the HttpClient.

Here's a sample console program absorbing the Telnyx.SharpNyx package and sending a message. Please note the numbers have been obscured. This program should return False + API error message.

```csharp
using System;
using Telnyx.SharpNyx;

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

            TelnyxRestClient rc = new TelnyxRestClient("V7XI3KGBJ3FrwIxTKq6zwIN1");

            rc.SendSMSAsync(new Message("+16508976777", "+16506003337", body)).Wait();

            Console.WriteLine(rc.IsQueued + " " + rc.Message);

            Console.ReadLine();
        }
    }
}