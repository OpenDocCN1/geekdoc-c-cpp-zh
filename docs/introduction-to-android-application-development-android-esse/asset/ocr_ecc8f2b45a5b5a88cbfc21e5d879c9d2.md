# ## Inserting a New Card

Now the TransitionAddActivity class must be implemented. Here's the onCreate() method of the Activity:

```
```java
public class TransitionAddActivity extends AppCompatActivity {
    private EditText nameEditText;
    private TextView initialTextView;
    private int color;
    private Intent intent;
    private Random randomGenerator = new Random();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_transition_add);

        nameEditText = (EditText) findViewById(R.id.name);
        initialTextView = (TextView) findViewById(R.id.initial);
        Button add_button = (Button) findViewById(R.id.add_button);

        intent = getIntent();
        int[] colors = getResources().getIntArray(R.array.initial_colors);
        color = colors[randomGenerator.nextInt(50)];

        initialTextView.setText("");
        initialTextView.setBackgroundColor(color);

        nameEditText.addTextChangedListener(new TextWatcher() {
            @Override
            public void onTextChanged(CharSequence s, int start, int before, int count) {
                if (count == 0) {
                    // add initialTextView
                    initialTextView.setText("");
                } else if (count == 1) {
                    // initialTextView set to first letter of nameEditText and
                    add name stringExtra
                }
            }
        });
    }
}
```
```