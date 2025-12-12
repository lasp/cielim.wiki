# Running tests

Cielim contains a suite of unit tests. In your local python environement, navigate to `cielim/Source/cielim-python` and run `pytest`
Tests requiring support-data will be skipped if the data is not found

# Radiometric accuracy

Cielim aims to be photo-metrically accurate, with no free parameters that need to be tuned by the user.
These images are all generated using the mission data:

* Position of the bodies and camera from Spice
* Publicly available shape models and albedo maps
* Camera parameters from published papers
* Exposure time and camera parameters from the corresponding FITS files


# Deimos Flyby

Left: EMM images

Right: Cielim images

<img width="307" height="336" alt="deimos_real2 (2)" src="https://github.com/user-attachments/assets/dc42922b-a1bc-485c-87fa-cc76ffa87fc4" />
<img width="296" height="336" alt="deimos_cielim2 (2)" src="https://github.com/user-attachments/assets/ef54168b-8021-47c1-8583-9d28e4c986c8" />

<img width="421" height="344" alt="deimos_real1 (2)" src="https://github.com/user-attachments/assets/b5b12f75-1641-46b6-9db8-16763ecdadeb" />
<img width="411" height="344" alt="deimos_cielim1 (2)" src="https://github.com/user-attachments/assets/927c523f-e697-410e-9527-406ab0db5a38" />


# Vesta

Left: Dawn images

Right: Cielim images

<img width="340" height="340" alt="11185023401" src="https://github.com/user-attachments/assets/23b40935-6d33-4ab2-bbea-61f428faa82e" />
<img width="340" height="340" alt="11-185T02_34_01 932" src="https://github.com/user-attachments/assets/50c1f5df-bf13-4684-88f1-fe90afa01164" />


<img width="340" height="340" alt="11204181602" src="https://github.com/user-attachments/assets/bf8bd58e-44bd-48d9-8576-adbde1b81321" />
<img width="340" height="340" alt="11-204T18_16_02 018" src="https://github.com/user-attachments/assets/02aa4dec-c227-41e3-91b9-ef74863544e2" />

