# Teacher Images Guide

This guide explains how to upload and manage teacher images for the STAR Tamil Arts of Rhythm website.

## 📁 Image Requirements

### File Format
- **Format:** JPG/JPEG or PNG
- **Recommended size:** 400x400 pixels (square)
- **File size:** Under 2MB per image
- **Quality:** High resolution, clear photos

### Naming Convention
All teacher images should follow this naming pattern:
```
[teachername].jpg or [teachername].jpeg
```
Examples:
- `ganesh.jpg`
- `dhana.jpg`
- `rakki.jpeg`

## 🎯 Current Teacher Images Needed

### Parai Teachers
1. **Teacher 1:** `parai-teacher1.jpg` (or specific name)
2. **Teacher 2:** `parai-teacher2.jpg` (or specific name)
3. **Teacher 3:** `rakki.jpg` ✅ **UPLOADED**

### Silambam Teachers
1. **Teacher 1:** `silambam-teacher1.jpg` (or specific name)
2. **Teacher 2:** `ganesh.jpg` ✅ **UPLOADED**
3. **Teacher 3:** `dhana.jpg` ✅ **UPLOADED**
4. **Teacher 4:** `silambam-teacher4.jpg` (or specific name)

### Oyilattam Teachers
1. **Teacher 1:** `oyilattam-teacher1.jpg` (or specific name)
2. **Teacher 2:** `oyilattam-teacher2.jpg` (or specific name)
3. **Teacher 3:** `oyilattam-teacher3.jpg` (or specific name)

### Karagam Teachers
1. **Teacher 1:** `karagam-teacher1.jpg` (or specific name)
2. **Teacher 2:** `karagam-teacher2.jpg` (or specific name)
3. **Teacher 3:** `karagam-teacher3.jpg` (or specific name)

## 📂 Upload Instructions

### Step 1: Prepare Your Image
1. **Crop to square** (1:1 aspect ratio)
2. **Resize to 400x400 pixels** (recommended)
3. **Save as JPG** with high quality
4. **Name the file** according to the naming convention above

### Step 2: Upload to Website
1. **Navigate to the `images/` folder** in your website directory
2. **Copy your image file** into this folder
3. **Ensure the filename matches** exactly what's referenced in the code

### Step 3: Update Code (if needed)
If you're using a new filename, you'll need to update the HTML file:

1. **Open `teams.html`**
2. **Find the teacher card** you want to update
3. **Update the image source** to match your new filename:

```html
<!-- Example: Updating a teacher image -->
<img src="images/rakki.jpg" alt="Rakki - Parai Teacher" class="team-image">
```

## 🎨 Image Guidelines

### Best Practices
- **Professional photos** - clear, well-lit, good quality
- **Consistent style** - similar lighting and background
- **Friendly expressions** - approachable and welcoming
- **Appropriate attire** - professional or traditional clothing
- **Good composition** - centered, not too close or far

### What to Avoid
- ❌ Blurry or low-quality images
- ❌ Inappropriate content
- ❌ Very large file sizes (>5MB)
- ❌ Non-square aspect ratios
- ❌ Dark or poorly lit photos

## 🔄 Updating Existing Images

### To Replace an Existing Image:
1. **Backup the old image** (optional)
2. **Upload the new image** with the same filename
3. **Refresh the website** to see the changes

### To Add a New Teacher:
1. **Upload the new image** to the `images/` folder
2. **Update `teams.html`** to include the new teacher card
3. **Follow the existing card structure** for consistency

## 📝 Current Status

### ✅ Uploaded Images
- `ganesh.jpg` - Silambam Teacher 2
- `dhana.jpg` - Silambam Teacher 3
- `rakki.jpeg` - Parai Teacher 3

### ⏳ Pending Images
- All other teacher images need to be uploaded
- Use the naming convention above for consistency

## 🆘 Troubleshooting

### Common Issues
1. **Image not showing:**
   - Check if the filename matches exactly (case-sensitive)
   - Ensure the image is in the `images/` folder
   - Verify the file extension is correct

2. **Image looks distorted:**
   - Make sure the image is square (1:1 aspect ratio)
   - Resize to 400x400 pixels for best results

3. **File too large:**
   - Compress the image using an online tool
   - Reduce the resolution while maintaining quality

### Need Help?
If you encounter any issues:
1. **Check the file path** in the HTML code
2. **Verify the image format** (JPG/PNG)
3. **Ensure proper naming** convention
4. **Test with a different browser** if needed

## 📞 Support
For technical support or questions about image uploads, please refer to the main website documentation or contact the development team.

---
*Last updated: [Current Date]*
*Total teachers: 13 (4 Parai, 4 Silambam, 3 Oyilattam, 3 Karagam)* 