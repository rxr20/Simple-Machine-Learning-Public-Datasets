# Sleep Health and Lifestyle Dataset

A small tabular dataset for exploring relationships between sleep, lifestyle, and health-related measurements.

## Source

- Kaggle: [Sleep Health and Lifestyle Dataset](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset)
- File: `Sleep_health_and_lifestyle_dataset.csv`
- The commonly distributed Kaggle CSV contains 374 participant records and 13 columns.

Please refer to the Kaggle page for the original dataset description and license/terms.

## Columns

| Column | Description |
|---|---|
| `Person ID` | Identifier assigned to each participant. Exclude it from model features. |
| `Gender` | Participant gender category. |
| `Age` | Participant age in years. |
| `Occupation` | Participant's occupation category. |
| `Sleep Duration` | Reported average sleep duration, in hours. |
| `Quality of Sleep` | Subjective sleep-quality rating on a 1–10 scale. |
| `Physical Activity Level` | Reported daily physical activity, in minutes. |
| `Stress Level` | Subjective stress rating on a 1–10 scale. |
| `BMI Category` | Categorical body-mass-index group. |
| `Blood Pressure` | Blood pressure stored as systolic/diastolic text, for example `120/80`. |
| `Heart Rate` | Heart rate in beats per minute. |
| `Daily Steps` | Reported number of steps per day. |
| `Sleep Disorder` | Sleep-disorder category: None, Insomnia, or Sleep Apnea. |

## Possible uses

- Explore associations between lifestyle variables and reported sleep quality.
- Build a regression model for Quality of Sleep.
- Build a classification model for Sleep Disorder.

## Data notes

- The dataset is a single snapshot per participant, not longitudinal sleep tracking.
- Quality of Sleep and Stress Level are subjective ratings.
- Blood Pressure combines two measurements in one text field. Parse it into systolic and diastolic values before using it as numeric data.
- The sample is small and should be treated as an educational dataset. It is not suitable for medical diagnosis or clinical decisions.
- Associations in this dataset do not establish that one lifestyle factor causes a health outcome.

## Attribution

Dataset source: [uom190346a on Kaggle](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset).

