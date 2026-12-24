# Who vanished from the Spaceship Titanic?

![Spaceship Titanic results](docs/cover.jpg)

My notebooks for Kaggle competitions. This is the first one.

## The problem

In this Kaggle story, a spaceship carrying about 13,000 people hits something strange in space, and half of them vanish into another dimension. The ship's records survived, with some entries missing. For 8,693 passengers we know what happened. For the other 4,277 we have to work it out.

## The solution

A program that studies the passengers we know about, finds what the vanished ones had in common, and predicts the rest. **It gets about 4 out of 5 right.** A coin flip would get half.

## The thinking behind it

**1. Look before predicting.** Three patterns stood out before I trained anything:

![Share of passengers who vanished, by group](docs/eda.png)

- **Sleeping passengers.** 82% of the people in cryosleep (frozen for the trip) vanished, against 33% of those awake.
- **Spending.** 79% of the people who spent nothing on board vanished, against 30% of those who spent something. It's partly the same clue, because a frozen passenger can't go shopping.
- **Where they stayed.** About 70% vanished on decks B and C, and only 36% on deck E.

**2. Fill the gaps with common sense.** Many records have blanks. People who booked together usually came from the same planet, so I copy a missing answer from the group first. If a sleeping passenger's bill is blank, it was zero. If someone with a bill has a blank sleep status, they were awake.

**3. Give the program better clues.** The raw records don't say how big a family was, what share of a group was asleep, or how much of a bill went on luxuries. I worked those out and added them.

**4. Try many methods, not one.** I trained eight and compared them on passengers none of them had learned from.

## The results

| Method | Passengers predicted correctly |
|---|---|
| Vote of four models | 81.7% |
| CatBoost | 81.5% |
| Random forest | 81.1% |
| Support vector machine | 80.9% |
| XGBoost | 80.8% |
| Nearest neighbours | 80.0% |
| Logistic regression | 79.6% |
| Naive Bayes | 74.8% |

![Eight methods compared](docs/models.png)

These scores come from one group of 1,739 passengers, so luck plays a part. To check, I split the data five ways and tested CatBoost on each part in turn. It averaged **80.4%**, with parts ranging from 79.5% to 81.2%. That's the number I trust most.

**What I learned:** the seven stronger methods finish within about 2 points of each other. Swapping methods gains little, so the next improvement probably has to come from better clues.

## Run it yourself

```bash
git clone https://github.com/Pritom2357/kaggle-and-ML.git
cd kaggle-and-ML
pip install -r requirements.txt
cd Kaggle_Contests/spaceship-titanic
jupyter lab spaceship-titanic.ipynb
```

The data is included. A full run took 8 minutes on a laptop, nearly all of it CatBoost, and writes a `submission.csv` you can upload to Kaggle.

Data: [Spaceship Titanic on Kaggle](https://www.kaggle.com/competitions/spaceship-titanic). Code: [MIT](LICENSE).
