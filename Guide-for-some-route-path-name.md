## Here is a table representation of the suggested API endpoints for better clarity:

| **Category**           | **Action**                  | **Method** | **Endpoint**                  | **Description**                                                        |
| ---------------------- | --------------------------- | ---------- | ----------------------------- | ---------------------------------------------------------------------- |
| **Image Management**   | Upload Image                | `POST`     | `/images/upload`              | Upload an image with metadata.                                         |
|                        | Send Image to Trash         | `POST`     | `/images/trash`               | Move one or multiple images to the trash.                              |
|                        | Recover Image from Trash    | `POST`     | `/images/recover`             | Recover one or multiple images from the trash.                         |
|                        | Delete Images Permanently   | `DELETE`   | `/images/trash`               | Permanently delete one or multiple images from the trash.              |
|                        | Update Image Details        | `PUT`      | `/images/{image_id}`          | Update image metadata, such as name, description, or other properties. |
|                        | Move Image to Folder        | `POST`     | `/images/{image_id}/move`     | Move an image to a specified folder.                                   |
|                        | Batch Move Images to Folder | `POST`     | `/images/move`                | Move multiple images to a specified folder in a single request.        |
| **Folder Management**  | Create Folder               | `POST`     | `/folders`                    | Create a new folder.                                                   |
|                        | Delete Folder               | `DELETE`   | `/folders/{folder_id}`        | Permanently delete a folder and optionally its contents.               |
|                        | Rename Folder               | `PUT`      | `/folders/{folder_id}/rename` | Rename an existing folder.                                             |
|                        | Move Folder                 | `POST`     | `/folders/{folder_id}/move`   | Move a folder to another parent folder.                                |
|                        | Batch Delete Folders        | `DELETE`   | `/folders`                    | Delete multiple folders and optionally their contents.                 |
| **Additional Actions** | List Images in Folder       | `GET`      | `/folders/{folder_id}/images` | Retrieve a list of all images in a specific folder.                    |
|                        | List Trash Contents         | `GET`      | `/trash`                      | Retrieve a list of all images in the trash.                            |

