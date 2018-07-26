```java
// 0 – Prérequis : Exécution des tests avant de refactorer le code
// L’occasion ici de parler de TDD (et test en général)
public class PublicTransportProvider {

    //1- Le nom de la méthode n’est pas clair (elle est trop générique)
    //2- Renommer le paramètre "q" 
    public List<Journey> search(JourneyQuery q) {

        Optional<ConnectorResponse> connector = buildConnector(q);

        // 3 - Java 8
        // Utilisation des getter dans le stream()
        // Renaming du e dans la lambda
        List<Journey> journeys = null;
        if (connector.isPresent()) {
            journeys = connector.get().items.stream()
                    .map(e -> new Journey(e.id, e.value))
                    .collect(Collectors.toList());
        }

        // 4 – Utilisation de Java 8, la fonction .filter()
        // Au final, le bloc ci-dessous devient inutile
        if (journeys != null) {
            List<Journey> result = new ArrayList<>();
            // Renaming de j
            for (Journey j : journeys) {
                // 5 – Utilisation des Predicate en Java 8
                // 6 - extraction de la valeur magique "2" en constante
                // 7 – Si pas de méthode filter(), on attend au moins d’avoir une méthode explicite (extraction de la ligne)
                if (j.date.isAfter(LocalDateTime.now().plusHours(2l))) {
                    result.add(j);
                }
            }
            return result;
        }
        // 9 – Identification d’une valeure “null” en retour…
        return null;
    }

    // ---- end ----

    private Optional<ConnectorResponse> buildConnector(JourneyQuery query) {
        return Optional.of(new ConnectorResponse(query));
    }
}

// 10 - Ajout de tests aux cas aux limites ?
public class PublicTransportProviderTest {

    private PublicTransportProvider provider;

    @Before
    public void before() {
        provider = new PublicTransportProvider();
    }

    @Test
    public void search_queries100Journeys_returns1JourneysAfter2Hours() {
        List<Journey> journeys = provider.search(new JourneyQuery(100));
        assertThat(journeys).isNotNull();
        assertThat(journeys).hasSize(1);
        assertThat(journeys.get(0).date).isAfter(LocalDateTime.now().plusHours(2));
    }
}
```