# The central limit theorem with dice

**Roll one die and every result is equally likely. Average many dice and a bell curve appears. This small notebook shows how, how fast, and when the usual rule of thumb fails.**

![Distribution of the mean of 1, 2, 5, 30 and 300 dice against the normal curve: flat for one die, close to the curve from five dice on.](images/bell-curve.png)

## What it shows

- **Five dice are enough to look normal.** The flat distribution of one die turns into a triangle with two dice and is hard to tell from the normal curve with five.
- **The spread shrinks as σ / √n.** One die has a standard deviation of 1.71, the mean of 100 dice 0.17: a hundred times more data for ten times more precision. The measured values stay within 2 % of the theory from 1 to 3,000 dice.
- **"n = 30 is enough" is not a law.** For a fair die the error of the normal curve is below 1 % from three dice on. For a loaded die that shows a one 95 % of the time it is still 7 % with 30 dice and 2 % with 300.

![Left: measured spread of the mean on the theoretical line. Right: distance to the normal curve for a fair and a loaded die.](images/spread-and-speed.png)

The error is the largest gap between the exact distribution of the sum and the normal curve, computed without simulation. The code is in [CLT.ipynb](CLT.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## License

MIT, see [LICENSE](LICENSE).
