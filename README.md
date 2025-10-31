# multiplication-table
Petit programme Python qui génère les tables de multiplication.

"""
Multiplication Table Generator
------------------------------
Ce programme affiche les tables de multiplication d'un nombre choisi par l'utilisateur.
Auteur : Amadou Ka
Date : 2025-10-29
"""

def table(base, limit=10):
    """
    Affiche la table de multiplication d'un nombre.
    """
    print(f"\nTable de {base} :")
    for n in range(1, limit + 1):
        print(f"{base} x {n} = {base * n}")
    print("-" * 20)

def main():
    """
    Fonction principale du programme.
    """
    print("=== Générateur de tables de multiplication ===")
    try:
        base = int(input("Entrez un nombre pour voir sa table : "))
        limit = int(input("Jusqu’à combien multiplier ? (ex: 10) : "))
        table(base, limit)
    except ValueError:
        print("❌ Veuillez entrer des nombres valides.")

if __name__ == "__main__":
    main()

