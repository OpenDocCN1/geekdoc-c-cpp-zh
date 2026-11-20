```
164 JOptionPane.showMessageDialog( this, "Correct! Good job!",
165    "Correct", JOptionPane.PLAIN_MESSAGE );
166 } // end if
167 else
168 {
169    JOptionPane.showMessageDialog( this, "Incorrect. Try again.",
170       "Incorrect", JOptionPane.PLAIN_MESSAGE );
171 } // end else
172 } // end method checkAnswerJButtonActionPerformed
173
174 // retrieve equation from web service and display left side to user
175 private void generateButtonActionPerformed(
176    java.awt.event.ActionEvent evt )
177 {
178    try
179    {
180       // URL of the EquationGeneratorJSON service, with parameters
181       String url = String.format( "http://localhost:8080/" +
182          "EquationGeneratorJSON/resources/equation/%s/%d",
183          operation, difficulty );
184
185       // open URL and create a Reader to read the data
186       InputStreamReader reader =
187          new InputStreamReader( new URL( url ).openStream() );
188
189       // convert the JSON back into an Equation object
190       Equation equation =
191          new Gson().fromJson( reader, Equation.class );
192
193       // update the internal state and GUI to reflect the equation
194       answer = equation.getResult();
195       equationLabel.setText( equation.getLeftHandSide() + " = " );
196       checkAnswerJButton.setEnabled( true );
197    } // end try
198    catch ( Exception exception )
199    {
200       exception.printStackTrace();
201    } // end catch
202 } // end method generateJButtonActionPerformed
203
204 // obtains the mathematical operation selected by the user
205 private void operationJComboBoxItemStateChanged(
206    java.awt.event.ItemEvent evt )
207 {
208    String item = ( String ) operationJComboBox.getSelectedItem();
209
210    if ( item.equals( "Addition" ) )
211       operation = "add"; // user selected addition
212    else if ( item.equals( "Subtraction" ) )
213       operation = "subtract"; // user selected subtraction
214    else
215       operation = "multiply"; // user selected multiplication
216 } // end method operationJComboBoxItemStateChanged
```