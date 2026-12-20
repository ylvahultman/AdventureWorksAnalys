## Försäljningsanalys av AdventureWorks2025

1. Öppna projektet i VS Code.
2. Öppna notebooken `notebook.ipynb`.
3. Aktivera projektets virtuella Pythonmiljö.
4. Kontrollera att SQL Server och databasen AdventureWorks2025 finns tillgängliga.
5. Anpassa anslutningsinställningarna i notebookens första kodcell.

Innan notebooken körs behövsen fungerande SQL Server-anslutning med lämplig ODBC-drivrutin.
Anslutningen konfigureras i notebookens första kodcell: ange servernamn, eventuell port och autentiseringsmetod.
Vid Windowsautentisering används auth = "windows" och inga separata SQL-inloggningsuppgifter behöver anges. 
Vid SQL-autentisering behöver användaren konfigurera sina egna inloggningsuppgifter lokalt.

6. Kör notebookens celler via `Run all`.

## Pythonpaket som installerats för projektet (se detaljer i requirements.txt)

- `pyodbc`
- `sqlalchemy`
- `pandas`
- `matplotlib`
- `jupyter`
