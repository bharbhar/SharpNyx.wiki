This is the async method to send messages.

```csharp
        public async System.Threading.Tasks.Task SendSMSAsync(Message msg)
        {
            //Try POST to Telnyx API
            try
            {
                MessageClientSetup(msg);

                FormUrlEncodedContent content = new FormUrlEncodedContent(values);

                HttpResponseMessage response = await client.PostAsync(TelnyxAPIUrl, content);

                //Await for the response to finish
                ReponseString = await response.Content.ReadAsStringAsync();

                //Parse response into JSON object
                JObject o = JObject.Parse(ReponseString);

                //Get the status from the response - status is returned for both failed and successful messages
                Status = (string)o["status"];

                //Set IsQueued to true if Status is queueud
                IsQueued |= Status == "queued";

                //Return our own message if it is not generated
                Message = (IsQueued) ?  "Message queued" : (string)o["message"];
            }
            //Something wrong with the request
            catch (Exception x) 
            { 
                throw x;
            }
        }