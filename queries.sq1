-- 1. Скільки пасажирів і скільки вижило
SELECT COUNT(*), SUM(Survived)
FROM Titanic_Dataset;

-- 2. Частка виживших за статтю
SELECT Sex, AVG(Survived)
FROM Titanic_Dataset
GROUP BY Sex;

-- 3. Частка виживших за класом квитка
SELECT Pclass, AVG(Survived)
FROM Titanic_Dataset
GROUP BY Pclass;
