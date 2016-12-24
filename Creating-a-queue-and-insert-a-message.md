`using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using Microsoft.WindowsAzure; // Namespace for CloudConfigurationManager
using Microsoft.WindowsAzure.Storage; // Namespace for CloudStorageAccount
using Microsoft.WindowsAzure.Storage.Queue; // Namespace for Queue storage types
using Microsoft.WindowsAzure.Storage.Auth;
namespace WindowsFormsApplication1
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            try
            {
           
            StorageCredentials credentials = new StorageCredentials("shameeraq", "sUeutwIY7XjsdicoMDfI8IXdjQtxKWpqMdnDEqSHq/LQA76R2+OhGv0TCV3Ua7X5fVFpqDEnEPxmIYl737nZzw==");
            CloudStorageAccount storageAccount = new CloudStorageAccount(credentials, true);

            // Create the queue client.
            CloudQueueClient queueClient = storageAccount.CreateCloudQueueClient();

            // Retrieve a reference to a container.
            CloudQueue queue = queueClient.GetQueueReference("sam");

                // Create the queue if it doesn't already exist
               
                InsertMessage();
                Peek();
            }
            catch (Exception ex)
            {

            }
        }

async  Task<CloudQueue> InsertMessage()
        {

            StorageCredentials credentials = new StorageCredentials("shameeraq", "rQEbW1k/RwfLM9aLlQjC7ql+Dve0PRlF2+VS9FnTNUM93717qw1Hrh+R912qiwqIIBkwfGc0BUrrEO5+iwKT2Q==");
            CloudStorageAccount storageAccount = new CloudStorageAccount(credentials, true);


            // Create the queue client.
            CloudQueueClient queueClient = storageAccount.CreateCloudQueueClient();

            // Retrieve a reference to a queue.
            CloudQueue queue = queueClient.GetQueueReference("sam");

            // Create the queue if it doesn't already exist.
            queue.CreateIfNotExists();

            // Create a message and add it to the queue.
            CloudQueueMessage message = new CloudQueueMessage("Hello, World1");
            try
            {         
                queue.AddMessage(message);
            }
            catch (Exception ex3)
            {
                
            }
            return queue;
            //return queue;

        }

        public void Peek()
        {
            // Retrieve storage account from connection string
            StorageCredentials credentials = new StorageCredentials("shameeraq", "rQEbW1k/RwfLM9aLlQjC7ql+Dve0PRlF2+VS9FnTNUM93717qw1Hrh+R912qiwqIIBkwfGc0BUrrEO5+iwKT2Q==");
            CloudStorageAccount storageAccount = new CloudStorageAccount(credentials, true);



            // Create the queue client
            CloudQueueClient queueClient = storageAccount.CreateCloudQueueClient();

            // Retrieve a reference to a queue
            CloudQueue queue = queueClient.GetQueueReference("sam");

            // Peek at the next message
            CloudQueueMessage peekedMessage = queue.PeekMessage();

            // Display message.
           // Console.WriteLine(peekedMessage.AsString);
            MessageBox.Show(peekedMessage.AsString);



        }


    }
}
`