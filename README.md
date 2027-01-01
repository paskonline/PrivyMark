# PrivyMark

**Private PDF Watermarker**  
A lightweight, browser-based tool for adding purpose watermarks to PDF documents before sharing them.

> **GitHub repository description**  
> Private, browser-based PDF watermarking. Add repeated purpose watermarks, preview pages, and export PDFs locally without uploading document files to a processing server.

## Features

- Open PDF files from your device or drag and drop them into the app.
- Preview PDF pages before exporting.
- Add custom watermark text, including Sinhala text where the required font can be loaded.
- Choose repeated diagonal, repeated horizontal, or centered watermark layouts.
- Adjust font size, rotation, opacity, spacing, and color.
- Apply the watermark to all pages or only the first page.
- Export a separate watermarked PDF while keeping the original file unchanged.
- Choose a preferred output-size target (1 MB, 2 MB, 5 MB, 10 MB, or no target).

## Use the hosted app

After GitHub Pages is enabled, open the published Pages URL shown in your repository's **Settings → Pages** section.

## Deploy on GitHub Pages

This is a static website. It does not require Node.js, a build step, or a backend server.

1. Create a new GitHub repository, for example `privymark-pdf-watermarker`.
2. Upload the files in this package to the **root** of the repository:
   - `index.html`
   - `README.md`
   - `.nojekyll`
3. Commit the files to the `main` branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for the Pages deployment to finish. The published URL will appear in the Pages settings.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Privacy and external resources

- PDF files selected in the app are processed in the user's browser. This app does not send selected PDF files to a PrivyMark processing server.
- The app loads PDF.js, pdf-lib, and (when needed) Sinhala font support from third-party CDN/font hosts. An internet connection is therefore required for those resources.
- GitHub Pages publishes the website publicly. Do not commit personal documents, sample IDs, certificates, employee letters, or other private files to this repository.
- Browser extensions, a compromised device, or third-party scripts outside this project's control may affect privacy. For highly sensitive documents, use the app only on a trusted device and network.

## File-size behavior

The selected MB value is a **target**, not a guaranteed maximum. The app prioritizes preserving the source PDF's existing image quality and will warn when the exported file exceeds the selected target. It does not silently downsample document images.

## Known limitations

- Password-protected or encrypted PDFs are not supported.
- Editing a digitally signed PDF can invalidate its existing digital signatures.
- Complex PDFs may render or export differently depending on browser support and PDF features.
- Sinhala watermark support depends on successful loading of the Sinhala font resource.
- Very large PDFs may require substantial memory in the browser.

## Local use

You can also download `index.html` and open it in a modern browser. Internet access is still required to load the external PDF and font libraries.

## License

No open-source license is included yet. Unless a license is added by the repository owner, the source remains subject to the default copyright rules. Add a license file before inviting others to reuse, modify, or redistribute the code.
