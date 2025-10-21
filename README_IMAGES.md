# Adding Your Profile Images

To add your actual profile images to the portfolio, follow these steps:

## 1. Prepare Your Images
- Save your three profile images as:
  - `profile1.jpg` (or .png)
  - `profile2.jpg` (or .png) 
  - `profile3.jpg` (or .png)
- Recommended size: 300x300 pixels for the main image, 80x80 pixels for gallery thumbnails
- Make sure images are square for best results

## 2. Update the HTML
Replace the placeholder SVG images in `index.html` with your actual images:

### Main Profile Picture (line 72):
```html
<img src="profile1.jpg" alt="Vishnu M Profile Picture" class="profile-img">
```

### Gallery Images (lines 82, 85, 88):
```html
<!-- First gallery item -->
<img src="profile1.jpg" alt="Profile 1" class="gallery-img">

<!-- Second gallery item -->
<img src="profile2.jpg" alt="Profile 2" class="gallery-img">

<!-- Third gallery item -->
<img src="profile3.jpg" alt="Profile 3" class="gallery-img">
```

## 3. Update JavaScript (Optional)
If you want to use different images for the gallery functionality, update the `profileImages` array in `scipt.js` (around line 421):

```javascript
const profileImages = [
    'profile1.jpg',
    'profile2.jpg', 
    'profile3.jpg'
];
```

## 4. Image Optimization Tips
- Use WebP format for better compression if possible
- Compress images to reduce file size
- Ensure images are high quality but not too large (under 500KB each)

## Current Features
- ✅ Interactive profile picture gallery
- ✅ Hover effects on gallery items
- ✅ Smooth transitions between images
- ✅ Responsive design for mobile devices
- ✅ Cyber-tech styling with green glow effects

The portfolio is ready to use with placeholder images, and you can easily replace them with your actual photos following the steps above!

