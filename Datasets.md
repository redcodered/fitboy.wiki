This page aims to give insight into the datasets used in this project, how they are structured, the unique challenges and advantages posed by each, and how they are integrated into the project. Also detailed are the database backends used to store user information and observations (observations being an umbrella term for nutrition diary entries, weight or physical measurements, medical observations such as heart rate or blood oxygen saturation, etc). 

## Nutrition Datasets

Currently, two datasets are in use by this project: the USDA-issued SR28 Dataset, which is the latest in a set of periodic comprehensive nutrition data sourced by peer-verified scientists, and the Open Foods Dataset, which is a crowd-sourced, comprehensive, free-form (non-normalized) dataset of tens of thousands of food items and supplements from around the world. Each set has its own distinctive advantages and both can be used in tandem to provide the best user experience.

### SR28 (USDA) Dataset

This dataset is released by the USDA; it is highly normalized and has relied on a stable format for decades. The database is released in both ASCII and Microsoft Access formats. The ASCII format is--for lack of a better word, just weird, so I ended up pulling the information out of the access format database and putting it into an SQLite database and a PostgreSQL instance. The SQLite database serves the purpose of initially populating the PostgreSQL database, as well as, in the future, allowing the web browser to store a small subset of data locally to increase responsiveness and enable app usage offline.

### Open Foods Dataset

This is a massive, crowd-sourced dataset of food items from around the world. While many records share at least some fields, the whole thing is largely denormalized which presents several challenges. Since the database is in MongoDB format, I will, at least initially, aim to make this project access the information in its native format, then copy relevant information into a secondary database for future use and reference. 