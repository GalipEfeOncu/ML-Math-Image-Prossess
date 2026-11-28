# Image Gradient and Edge Detection

A Windows Forms coursework exercise showing how image edges emerge from local pixel differences.

**Status:** Coursework · **Stack:** C# · .NET 8 · Windows Forms · System.Drawing

## What it does

- Loads a bitmap and displays it alongside a grayscale edge image.
- Computes horizontal and vertical central differences from the red channel and combines their magnitudes per pixel.

## Getting started

On Windows, install the .NET 8 SDK and open the [Visual Studio solution](./ML_Math_Image_Prossess/ML_Math_Image_Prossess.sln). Restore the project's dependencies and press **F5**.

Load a JPG, PNG or BMP image, then apply the filter.

## Project structure

- [`Form1.cs`](./ML_Math_Image_Prossess/Form1.cs) contains image loading and the gradient calculation.

## Scope and limitations

The filter operates on an 800 × 600 working image using a direct finite-difference implementation.

## License

See [LICENSE](./LICENSE).
