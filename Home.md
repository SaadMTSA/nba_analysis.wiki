```python
from nba_analysis import NBAPlayer
from nba_analysis.plotters import plot_scatter_shots, plot_hex_shots, plot_fgp_range_curve
```

### Get a List of All Players


```python
players = NBAPlayer.get_players_list(is_active=True)
```

### Fetch the Player Wanted


```python
jh = players['James Harden']
```

### Get shot stats (Made and Missed Field Goals)


```python
jh_shots = jh.get_shot_details(made_miss=False)
missed = jh_shots[jh_shots.SHOT_MADE_FLAG == 0]
made = jh_shots[jh_shots.SHOT_MADE_FLAG == 1]
```

### Plots density of Field Goal Attemps per Location


```python
ax = plot_hex_shots(jh_shots.LOC_X, jh_shots.LOC_Y)
```


![png](output_8_0.png)


### Plots density of Field Goal Makes per Location


```python
ax = plot_hex_shots(made.LOC_X, made.LOC_Y)
```


![png](output_10_0.png)


### Plots density of Field Goal Misses per Location


```python
ax = plot_hex_shots(missed.LOC_X, missed.LOC_Y)
```


![png](output_12_0.png)


### Scatter Plot for All Shot Attempts (Made : Green, Missed: Red)


```python
ax = plot_scatter_shots(made.LOC_X, made.LOC_Y, missed.LOC_X, missed.LOC_Y)
```


![png](output_14_0.png)


### Plotting Field Goal Percentage vs. Range Curve


```python
ax = plot_fgp_range_curve(jh_shots.SHOT_DISTANCE, jh_shots.SHOT_MADE_FLAG)
```


![png](output_16_0.png)

