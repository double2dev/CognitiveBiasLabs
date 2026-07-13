# Contributing to Cognitive Bias Labs

First off, thank you for considering contributing to Cognitive Bias Labs! It's people like you that make this community such a great resource for critical thinkers.

## How Can I Contribute?

### 1. Reporting Bugs on the Platform
If you find a bug on [cognitivebiaslabs.com](https://cognitivebiaslabs.com), please check the [Issues](../../issues) tab to see if it has already been reported. If not, open a new issue using the **Bug Report** template. Please include:
* Your operating system and browser.
* Steps to reproduce the bug.
* Expected vs. actual behavior.

### 2. Suggesting New Features or Tests
We are always looking for new cognitive biases to turn into interactive tests! If you have a great idea, please open an issue using the **Feature Request** template. Provide as much detail as possible, including:
* The name of the cognitive bias.
* A brief explanation of how a test for it might work.

### 3. Expanding the Open Dataset
We maintain an open-source JSON dataset of cognitive biases in `data/cognitive-biases.json`. To add a new bias or improve an existing definition:
1. Fork the repository.
2. Create a new branch (`git checkout -b add-new-bias`).
3. Make your changes to `data/cognitive-biases.json` following the existing schema.
4. Commit your changes (`git commit -m 'Add Halo Effect to dataset'`).
5. Push to the branch (`git push origin add-new-bias`).
6. Open a Pull Request.

## Dataset Schema Guidelines
When adding to `cognitive-biases.json`, please ensure your entry follows this format:
- `id`: lowercase, hyphen-separated (e.g., `halo-effect`)
- `name`: Title Case (e.g., `Halo Effect`)
- `category`: The psychological category (e.g., `Memory bias`)
- `description`: A clear, academic but accessible definition.
- `example`: A relatable, real-world example.

Thank you for helping us make the world a little more rational!
