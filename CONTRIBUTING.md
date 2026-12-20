# Bidra

Dessa arbetsregler gäller teamet, inklusive owners och agenter. Vi ändrar
aldrig `main` direkt, inte heller dessa regler.

## Arbetssätt

1. Skapa en branch från senaste `main` och gör en liten, fokuserad ändring.
2. Kör relevanta kontroller och öppna en pull request mot `main`.
3. Beskriv syftet, ändringen och vad som har verifierats. Åtgärda kommentarer
   och misslyckade kontroller.
4. Vänta på obligatoriska checks, till exempel sajtens `site-check`.
5. Merga med squash. GitHub raderar sedan branchen automatiskt.

Reviews och ifrågasättanden är välkomna. Publika repos kräver tekniskt en PR
för `main`, även för admins, men just nu krävs 0 godkännanden. Det är alltså
inte en genomförd review eller kvalitetsgaranti. Kravet kan höjas senare när
teamets arbetssätt motiverar det.

## Commits, PR:er och säkerhet

- Skriv tydliga commits och PR-texter med syfte och relevanta kontroller.
- Lägg aldrig hemligheter, känsliga data eller personuppgifter i kod, commits,
  issues, PR:er, loggar eller actions.
- Människan granskar resultatet och står som författare. AI-attribution hör
  inte hemma i commits, PR:er eller kodkommentarer.
- Endast GitHub-ägda actions är tillåtna. Håll actions-behörigheter minsta
  möjliga och lämna tredjepartsactions utanför våra workflows.
- Rapportera buggar med issue-formuläret, utan hemligheter eller känsliga data.

## Tekniskt skydd och arbetsregel

Publika repos har tekniskt main-skydd med PR, linear history och inga
bypassundantag. Squash är den enda merge-metoden. I privata repos gäller samma
PR-flöde som arbetsregel, eftersom GitHub Free inte kan upprätthålla
motsvarande skydd tekniskt där. En inställning får aldrig beskrivas som
aktivare än den är.

## Ändra reglerna

Föreslå ändringar av dessa regler i en egen PR mot detta repo. Förklara varför
ändringen behövs och hur den påverkar arbetssättet. Om en teknisk inställning
ändras, uppdatera dokumentationen så att den beskriver det faktiska läget.
