
# GreenHarvest

GreenHarvest is a web application that leverages machine learning and deep learning to assist farmers in making informed decisions about crop selection, disease detection, and fertilizer recommendations.

## Features

- **Crop Recommendation:** Suggests the best crops to cultivate based on soil and environmental conditions.
- **Plant Disease Detection:** Identifies plant diseases from images using a deep learning model.
- **Fertilizer Recommendation:** Recommends suitable fertilizers based on soil nutrient analysis.
- **User-Friendly Interface:** Clean and responsive UI built with Bootstrap.

## Project Structure

```
app.py
config.py
Data/
models/
static/
templates/
utils/
```

- `app.py`: Main Flask application.
- `config.py`: Configuration settings.
- `Data/`: Contains datasets (e.g., `fertilizer.csv`).
- `models/`: Pre-trained ML/DL models.
- `static/`: Static files (CSS, images, JS).
- `templates/`: HTML templates for the web interface.
- `utils/`: Utility scripts for disease, fertilizer, and model handling.

## Setup Instructions

1. **Clone the repository:**
   ```sh
   git clone https://github.com/shivam2144/GreenHarvest.git
   cd Greenharvest
   ```

2. **Create a virtual environment:**
   ```sh
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```sh
   pip install -r requirements.txt
   ```

4. **Run the application:**
   ```sh
   python app.py
   ```

5. **Access the app:**
   Open your browser and go to `http://127.0.0.1:5000/`

## Deployment

- The project includes a `Procfile` and `Runtime.txt` for deployment on platforms like Heroku.

## License

This project is licensed under the MIT License.

## Acknowledgements

- [Bootstrap](https://getbootstrap.com/)
- [Flask](https://flask.palletsprojects.com/)
- Machine Learning and Deep Learning communities

![1](https://github.com/user-attachments/assets/378e748b-66f3-4ce6-a6a4-0739fb4ead92)
![2](https://github.com/user-attachments/assets/7774ad60-895f-4953-a20a-0752ec866073)
![3](https://github.com/user-attachments/assets/a7e67e4d-c19c-49c0-a8d8-fd5137a89bb2)
![11](https://github.com/user-attachments/assets/d7744d0b-f8b9-46fe-8613-e18cf2898140)
![22](https://github.com/user-attachments/assets/faabf041-7d64-45d3-9bb2-2ad808bab696)
![33](https://github.com/user-attachments/assets/081a85ba-aba0-4100-a7a5-5a9a707ad951)
![44](https://github.com/user-attachments/assets/206ee1aa-40d2-456c-a86a-694d19301ad4)
![55](https://github.com/user-attachments/assets/fc3014a6-dec4-47c5-8c4a-a54ea42b9762)
![66](https://github.com/user-attachments/assets/5cdf1c77-b71b-488c-a29e-0fa9ec77c087)



---

*Improving Agriculture, Improving Lives, Cultivating Crops To Make Farmers Increase Profit.*

