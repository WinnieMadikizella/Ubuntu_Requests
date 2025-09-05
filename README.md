# Ubuntu Image Fetcher

A mindful Python tool to fetch and organize images from the web, built on the principles of **Ubuntu** — *“I am because we are.”*  
This project demonstrates the use of Python’s `requests` library for web communication, directory management with `os`, and error handling with respect and community in mind.

---

## Features
- **Community**: Connects to the wider web to fetch images.  
- **Respect**: Handles errors gracefully without crashing.  
- **Sharing**: Saves all images in a well-organized `Fetched_Images` directory.  
- **Practicality**: Provides a real-world tool for mindful content gathering.  
- **Safety**: Includes basic error handling for unreliable connections.  

---  

## Requirements
- Python 3.x  
- `requests` library  

Install dependencies:
```bash
py -m pip install requests
```

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/Ubuntu_Requests.git
   cd Ubuntu_Requests 

2. Run the script:
   ```bash
   py ubuntu_image_fetcher.py

3. Enter a valid image URL when prompted, for example: https://picsum.photos/200/300 

4. The image will be saved in: Fetched_Images/

## Possible Extensions (Challenge Ideas)
- Handle multiple URLs in one run.
- Skip duplicate images.
- Add checks for safe HTTP headers before saving content.
- Warn users when downloading from unknown sources.
## Ubuntu Principles in Practice
- Community → Connecting to shared online resources.
- Respect → Errors are handled kindly, without breaking the flow.
- Sharing → Fetched images are stored neatly for future use.
- Practicality → Solves a real-world need while staying simple.

“A person is a person through other persons.” — Ubuntu Philosophy
