# Cloudinary Setup Guide — Node.js & Express

A complete guide to uploading, updating, and deleting images with **Cloudinary** + **Multer** in a Node.js/Express app.

---

## Why Cloudinary?

Hosting user-uploaded images directly in your database (MongoDB, MySQL, etc.) bloats it fast. A 5MB photo per user adds up quickly. Instead, upload to a cloud service like Cloudinary and store just the URL in your database.

**Cloudinary handles:**
- Storage (cloud-hosted, no disk management)
- Delivery (built-in CDN, fast worldwide)
- Transformations (resize, crop, format — on the fly via URL)

---

## 1. Create a Free Cloudinary Account

Register here: [cloudinary.com/users/register/free](https://cloudinary.com/users/register/free)

After signing up, find your credentials in the Cloudinary dashboard:
- **Cloud Name**
- **API Key**
- **API Secret**

---

## 2. Install Required Packages

```bash
npm install cloudinary multer-storage-cloudinary multer
```

| Package | Purpose |
|---------|---------|
| `cloudinary` | Cloudinary SDK — upload, delete, transform images |
| `multer-storage-cloudinary` | Connects Multer to Cloudinary (files go to cloud instead of disk) |
| `multer` | Express middleware — parses `multipart/form-data` file uploads (like body-parser but for files) |

---

## 3. Environment Variables

Add your Cloudinary credentials to `.env`:

```env
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

> Never commit `.env` to git — add it to `.gitignore`

---

## 4. Create Config Files

```bash
mkdir config
touch config/cloudinary.js config/multer.js
```

### `config/cloudinary.js` — Cloudinary SDK configuration

```js
const cloudinary = require('cloudinary').v2;
require('dotenv').config();

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

module.exports = cloudinary;
```

### `config/multer.js` — Multer with Cloudinary storage

```js
const multer = require('multer');
const { CloudinaryStorage } = require('multer-storage-cloudinary');
const cloudinary = require('./cloudinary');

const storage = new CloudinaryStorage({
  cloudinary: cloudinary,
  params: {
    folder: 'my-app-uploads',                    // folder name in Cloudinary
    allowed_formats: ['jpg', 'jpeg', 'png'],     // accepted file types
  },
});

module.exports = multer({ storage: storage });
```

> `CloudinaryStorage` tells Multer to send uploaded files directly to Cloudinary instead of saving them to your local disk.

---

## 5. Create the Upload Form (Frontend)

Two important attributes:
- `enctype="multipart/form-data"` — tells the browser to send files (not just text)
- `type="file"` — creates the file picker input

### HTML / EJS / HBS form:

```html
<form action="/items" method="POST" enctype="multipart/form-data">
  <input type="text" name="title" placeholder="Item title" />
  <input type="text" name="description" placeholder="Description" />
  <input type="number" name="price" placeholder="Price" />
  <input type="file" name="image" />
  <button type="submit">Create</button>
</form>
```

> The `name="image"` must match what you use in `upload.single('image')` on the backend.

---

## 6. Routes — Create, Update, Delete with Images

### Import at the top of your controller:

```js
const upload = require('../config/multer');
const cloudinary = require('../config/cloudinary');
```

### POST — Create with image upload

```js
router.post('/', upload.single('image'), async (req, res) => {
  try {
    // req.file is provided by Multer after Cloudinary upload
    // req.file.path  = the Cloudinary URL (e.g., https://res.cloudinary.com/...)
    // req.file.filename = Cloudinary's unique ID (used for deletion later)

    const newItem = await Item.create({
      ...req.body,
      image: {
        url: req.file.path,
        cloudinary_id: req.file.filename,
      },
    });

    res.redirect('/items');
  } catch (err) {
    console.error(err);
    res.status(500).send('Error creating item');
  }
});
```

### PUT — Update with new image (delete old one)

```js
router.put('/:id', upload.single('image'), async (req, res) => {
  try {
    const item = await Item.findById(req.params.id);

    // If a new image was uploaded, delete the old one from Cloudinary
    if (req.file && item.image?.cloudinary_id) {
      await cloudinary.uploader.destroy(item.image.cloudinary_id);
      item.image.url = req.file.path;
      item.image.cloudinary_id = req.file.filename;
    }

    // Update other fields
    item.title = req.body.title;
    item.description = req.body.description;
    item.price = req.body.price;

    await item.save();
    res.redirect(`/items/${req.params.id}`);
  } catch (err) {
    console.error(err);
    res.status(500).send('Error updating item');
  }
});
```

> Always delete the old image from Cloudinary before replacing it — otherwise unused images pile up in your storage.

### DELETE — Remove item + its Cloudinary image

```js
router.delete('/:id', async (req, res) => {
  try {
    const item = await Item.findById(req.params.id);

    // Delete image from Cloudinary (if it exists)
    if (item.image?.cloudinary_id) {
      await cloudinary.uploader.destroy(item.image.cloudinary_id);
    }

    // Delete from database
    await item.deleteOne();
    res.redirect('/items');
  } catch (err) {
    console.error(err);
    res.status(500).send('Error deleting item');
  }
});
```

> Check for `cloudinary_id` before calling `.destroy()` — not every item may have an uploaded image.

---

## 7. Database Model

Store just the URL and Cloudinary ID — not the image itself:

### Mongoose (MongoDB):

```js
const itemSchema = new mongoose.Schema({
  title: String,
  description: String,
  price: Number,
  image: {
    url: String,           // Cloudinary URL (for displaying)
    cloudinary_id: String, // Cloudinary ID (for deleting/updating)
  },
});
```

---

## 8. Accessing the Uploaded Image

After Multer + Cloudinary processes the upload, `req.file` contains:

| Property | Value | Use for |
|----------|-------|---------|
| `req.file.path` | `https://res.cloudinary.com/your-cloud/image/upload/v123/folder/abc123.jpg` | Displaying the image |
| `req.file.filename` | `folder/abc123` | Deleting or replacing the image |

```js
// In your route after upload.single('image'):
console.log(req.file.path);      // full URL — save to DB, use in <img src>
console.log(req.file.filename);  // Cloudinary ID — save to DB, use for destroy()
```

---

## 9. Display in Views

### EJS:

```html
<img src="<%= item.image.url %>" alt="<%= item.title %>" />
```

### Handlebars (HBS):

```html
<img src="{{item.image.url}}" alt="{{item.title}}" />
```

### React:

```jsx
<img src={item.image.url} alt={item.title} />
```

---

## 10. Cloudinary Transformations (Bonus)

Cloudinary can transform images on the fly via URL parameters:

```
Original:
https://res.cloudinary.com/demo/image/upload/v123/photo.jpg

Resized to 300x300:
https://res.cloudinary.com/demo/image/upload/w_300,h_300,c_fill/v123/photo.jpg

Auto-format (WebP if supported):
https://res.cloudinary.com/demo/image/upload/f_auto/v123/photo.jpg

Both:
https://res.cloudinary.com/demo/image/upload/w_300,h_300,c_fill,f_auto,q_auto/v123/photo.jpg
```

Or configure in `multer.js` for auto-transformation on upload:

```js
const storage = new CloudinaryStorage({
  cloudinary: cloudinary,
  params: {
    folder: 'my-app-uploads',
    allowed_formats: ['jpg', 'jpeg', 'png'],
    transformation: [{ width: 500, height: 500, crop: 'limit' }],
  },
});
```

---

## Quick Checklist

```
[ ] 1. Create free Cloudinary account
[ ] 2. npm install cloudinary multer-storage-cloudinary multer
[ ] 3. Add CLOUDINARY_CLOUD_NAME, API_KEY, API_SECRET to .env
[ ] 4. Create config/cloudinary.js (SDK config)
[ ] 5. Create config/multer.js (Cloudinary storage)
[ ] 6. Add enctype="multipart/form-data" to upload forms
[ ] 7. Add upload.single('image') middleware to POST/PUT routes
[ ] 8. Save req.file.path (URL) and req.file.filename (ID) to database
[ ] 9. Delete old image from Cloudinary on update/delete
[ ] 10. Display images using the saved URL
```

---

## Documentation

- [Cloudinary Docs](https://cloudinary.com/documentation)
- [Multer Docs](https://www.npmjs.com/package/multer)
- [multer-storage-cloudinary](https://www.npmjs.com/package/multer-storage-cloudinary)
