# Cross-browser, responsive and performance testing

1. Test in current Chrome, Firefox, Safari and Edge where available.
2. In Developer Tools, use device emulation and test a narrow phone, tablet and desktop width.
3. Check horizontal overflow, readable text, navigation, images, forms, audio/video and keyboard focus.
4. Use responsive images: `srcset` and `sizes` when multiple image sizes are available.
5. Compress images and choose suitable dimensions; use WebP/AVIF where supported, with fallbacks if needed.
6. Add `loading="lazy"` to below-the-fold images; do not lazy-load the main hero image.
7. Minify production CSS/JS, remove unused code and avoid unnecessary libraries.
8. Give media dimensions to reduce layout shifts. Use modern formats and provide captions for meaningful video.
9. Network panel: compare transfer size, request count, load time and failed requests with cache disabled.
10. Recheck accessibility, contrast, alt text, labels and responsive behavior after optimization.
