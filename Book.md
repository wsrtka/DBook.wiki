Klasa Book posiada następujące atrybuty:

private static final IdGenerator idGen = new IdGenerator();

    private Integer bookID;

    private String title;
    private Float price;
    private BookType type;
    private String publisher;
    private Integer semester;
    private String author;
    private String isbn;
    private BookState state;

    private Map<String, Object> params;