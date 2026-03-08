# 📖 Data Dictionary — Road Accidents India 2019

All datasets cover **37 States and Union Territories** of India for the year 2019.  
Source: [Kaggle — Road Accidents in India](https://www.kaggle.com/datasets/aryakittukrishnasai/road-accidents-in-india)

---

## RA2019_A24.csv — Accidents by Traffic Control Type

| Column | Description |
|--------|-------------|
| States/UTs | Name of the State or Union Territory |
| Traffic Light Signal - Total number of Accidents | Accidents at traffic signal-controlled intersections |
| Traffic Light Signal - Persons Killed | Deaths at traffic signal intersections |
| Traffic Light Signal - Persons Injured - Grievously Injured | Serious injuries at signal intersections |
| Traffic Light Signal - Persons Injured - Minor Injury | Minor injuries at signal intersections |
| Police Controlled - * | Same metrics for police-controlled intersections |
| Stop Sign - * | Same metrics for stop-sign controlled intersections |
| Flashing Signal/Blinker - * | Same metrics for blinker/flashing signal junctions |
| Uncontrolled - * | Same metrics for uncontrolled intersections (includes Number & Rank) |
| Others - * | Same metrics for other control types |

---

## RA2019_A25.csv — Accidents by Weather Conditions

| Column | Description |
|--------|-------------|
| States/UTs | Name of the State or Union Territory |
| Sunny/Clear - Total Accidents - Number | Accidents during clear/sunny weather |
| Sunny/Clear - Total Accidents - Rank | State rank for accidents in sunny weather |
| Sunny/Clear - Persons Killed - Number | Deaths in sunny weather |
| Rainy - * | Same metrics for rainy conditions |
| Foggy and Misty - * | Same metrics for foggy/misty conditions |
| Hail/Sleet - * | Same metrics for hail or sleet conditions |
| Others - * | Same metrics for other weather types |

---

## RA2019_A26.csv — Accidents by Road User Type

| Column | Description |
|--------|-------------|
| States/UTs | Name of the State or Union Territory |
| Pedestrian - Number of Road Accidents | Accidents involving pedestrians |
| Pedestrian - Number of Persons - Killed | Pedestrian deaths |
| Pedestrian - Number of Persons - Grievously Injured | Serious pedestrian injuries |
| Pedestrian - Number of Persons - Minor Injured | Minor pedestrian injuries |
| Bicycles - * | Same metrics for cyclists |
| Two Wheelers - * | Same metrics for two-wheeler riders |
| Auto Rickshaws - * | Same metrics for auto-rickshaw occupants |
| Cars/Taxis/Vans - * | Same metrics for car/van occupants |
| Trucks/Lorries - * | Same metrics for truck/lorry occupants |
| Buses - * | Same metrics for bus occupants |

---

## RA2019_A29.csv — Victim Demographics by Gender

| Column | Description |
|--------|-------------|
| States/UTs | Name of the State or Union Territory |
| Pedestrian - Male | Male pedestrian accident victims |
| Pedestrian - Female | Female pedestrian accident victims |
| Pedestrian - Total | Total pedestrian accident victims |
| Bicycles - Male/Female/Total | Same breakdown for cyclists |
| Two Wheelers - Male/Female/Total | Same breakdown for two-wheeler riders |
| (and more vehicle types) | Consistent Male/Female/Total breakdown |

---

## RA2019_A29a.csv — Accidents by Vehicle Type

| Column | Description |
|--------|-------------|
| State/UTs | Name of the State or Union Territory |
| Bicycles | Accidents involving bicycles |
| Two Wheelers | Accidents involving motorcycles/scooters |
| Auto Rickshaws | Accidents involving auto-rickshaws |
| Cars, Taxis, Vans and LMV | Accidents involving light motor vehicles |
| Trucks/Lorries | Accidents involving heavy trucks |
| Buses | Accidents involving buses |
| Other Non-Motorized Vehicles (E-rickshaw etc.) | E-rickshaws and similar |
| Others | Other vehicle categories |
| Total | Total accidents across all vehicle types |

---

## RA2019_A29c.csv — Fatalities by Vehicle Type

Same structure as RA2019_A29a.csv but counts **persons killed** instead of number of accidents.

---

## RA2019_A32.csv — Victims by Age Group and Gender

| Column | Description |
|--------|-------------|
| State/UT | Name of the State or Union Territory |
| Less than 18 years - Male | Male victims under 18 |
| Less than 18 years - Female | Female victims under 18 |
| 18-25 Years - Male | Male victims aged 18–25 |
| 18-25 Years - Female | Female victims aged 18–25 |
| 25-35 Years - Male/Female | Victims aged 25–35 |
| 35-45 Years - Male/Female | Victims aged 35–45 |
| 45-60 Years - Male/Female | Victims aged 45–60 |
| 60 and Above - Male/Female | Victims aged 60+ |
| Age not known - Male/Female | Victims with unknown/unreported age |

---

## RA2019_A33.csv — Fatalities by Age Group and Gender

Same structure as RA2019_A32.csv but counts **persons killed** rather than total victims.

---

## RA2019_A35.csv — Accidents by Cause

| Column | Description |
|--------|-------------|
| States/UTs | Name of the State or Union Territory |
| Over-Speeding - Number of Accidents - Number | Accidents caused by over-speeding |
| Over-Speeding - Number of Accidents - Rank | State rank for over-speeding accidents |
| Over-Speeding - Persons Killed - Number | Deaths due to over-speeding |
| Drunken Driving/Consumption of Alcohol and Drugs - * | Same metrics for drunk/drugged driving |
| Jumping Red Light - * | Same metrics for red-light violations |
| Use of Mobile Phone - * | Same metrics for phone use while driving |
| Non-Use of Helmet - * | Same metrics for helmet-less riding |
| Non-Use of Seat Belt - * | Same metrics for seatbelt non-compliance |
| Others - * | Same metrics for other causes |

---

## Notes

- All injury columns use the categories: **Grievously Injured** and **Minor Injury**
- **Rank** columns indicate the state's national rank (1 = highest) for that metric
- Some states report "0" for certain categories due to unreported or inapplicable data
- "Age not known" entries suggest gaps in India's accident data reporting system
