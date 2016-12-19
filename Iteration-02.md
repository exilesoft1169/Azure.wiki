We have to create a new storage account for this create a blob type account.
After creating the blob account we need the blob account name and the account key
to upload the images and then create a container and we need the container url to
upload the images

I have created a sample application for this please click http://shameerauploadfiles.azurewebsites.net/

If the team service account is not linked then you can configure it typing team service in the browse in main menu
https://www.youtube.com/watch?v=u15SQ1fbhX8&t=619s
You can connect the team service repository to the web app in the deploy settings.

you can use commit and sync to synchronise the changes you have done to team service project and azure deployment

the code look like follows

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using Microsoft.WindowsAzure;
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Blob;
using Microsoft.WindowsAzure.Storage.Auth;
using System.Threading.Tasks;

namespace WebApplication3.Controllers
{
    public class UploadController : Controller
    {
        // GET: Upload
        public ActionResult Index()
        {
            return View();
        }
        public ActionResult Upload()
        {
            return View();
        }
        [HttpPost]
        public async Task<ActionResult> UploadImage(HttpPostedFileBase photo)
        {

            if ((photo != null) && (photo.ContentLength > 0) && !string.IsNullOrEmpty(photo.FileName))
            {
                byte[] fileBytes = new byte[photo.ContentLength];
                // await photo.InputStream.ReadAsync(fileBytes, 0, Convert.ToInt32(photo.ContentLength));
                await AddImageToBlobStorageAsync(photo);
            }


            // var imageUrl = await imageService.UploadPic(photo);
            //  TempData["UploadedImage"] = imageUrl.ToString();
            return RedirectToAction("Upload");
        }
        public async Task AddImageToBlobStorageAsync(HttpPostedFileBase image)
        {
            //  get the container reference
            var container = GetImagesBlobContainer();
            // using the container reference, get a block blob reference and set its type
            CloudBlockBlob blockBlob = container.GetBlockBlobReference(image.FileName);
            blockBlob.Properties.ContentType = image.ContentType;
            // finally, upload the image into blob storage using the block blob reference
            var fileBytes = new byte[image.ContentLength];
            await blockBlob.UploadFromStreamAsync(image.InputStream);
        }

        private CloudBlobContainer GetImagesBlobContainer()
        {
            // use the connection string to get the storage account
            try
            {
                StorageCredentials credentials = new StorageCredentials("shameerafiles", "6KiKij+z5CcVa54SJT2uY9dwdl6kM/2XERZR+5QPLojvI8r1HIlWo+CUcCEXulcTeyIQ9j5XlvB94EjIiNFrAg==");
                CloudStorageAccount storageAccount = new CloudStorageAccount(credentials, true);

                //var storageAccount = CloudStorageAccount.Parse(blobStorageConnectionString);
                // using the storage account, create the blob client*************8*******
                var blobClient = storageAccount.CreateCloudBlobClient();
                // finally, using the blob client, get a reference to our container
                var container = blobClient.GetContainerReference("image");
                // if we had not created the container in the portal, containerName would automatically create it for us at run time
                container.CreateIfNotExists();
                // by default, blobs are private and would require your access key to download.
                //   You can allow public access to the blobs by making the container public.   
                container.SetPermissions(
                    new BlobContainerPermissions
                    {
                        PublicAccess = BlobContainerPublicAccessType.Blob
                    });
                return container;
            }
            catch (Exception ex)
            {
                return null;
            }

        }



    }
}