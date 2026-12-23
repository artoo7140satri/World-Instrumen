# World Instruments — Image Intake

Static frontend for the instrument image intake form. The form authenticates users with Supabase Auth and sends uploads to the `instrument-image-intake` Edge Function. The Supabase service-role key remains server-side and is never included in this repository.

## GitHub Pages

In the repository settings, open **Pages** and set **Build and deployment** to **Deploy from a branch**, branch **main**, folder **/(root)**, then save. The site will be available at `https://artoo7140satri.github.io/World-Instrumen/` once GitHub finishes publishing it.

The ZIP workflow accepts up to 50 numbered image files (for example, `551.jpg`) per archive; each image must be at most 5 MB and the ZIP at most 50 MB.