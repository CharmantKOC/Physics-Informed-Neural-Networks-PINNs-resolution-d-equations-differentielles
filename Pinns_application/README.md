# PINNs — Applications

Trois applications de **Physics-Informed Neural Networks** pour résoudre des équations différentielles.

## Contenu

- **projectile.ipynb** : Trajectoire projectile 2D
- **masse_ressort.ipynb** : Oscillateur amorti
- **sir.ipynb** : Modèle épidémiologique SIR

## Installation

```bash
pip install torch numpy matplotlib scipy
```

## Utilisation

Ouvrir les notebooks Jupyter :
```bash
jupyter notebook projectile.ipynb
jupyter notebook masse_ressort.ipynb
jupyter notebook sir.ipynb
```

Chaque notebook contient le code complet pour définir le modèle PINN, l'entraîner et visualiser les résultats.

## Références

- Raissi et al. (2019) : Physics-informed neural networks
- Karniadakis et al. (2021) : Physics-informed machine learning
- Mamlankou (2024) : SIR model with PINNs
