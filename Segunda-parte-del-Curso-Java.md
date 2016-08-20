## Codigo: 

Para darle clic al boton cambiar el numero cero por el indicado en el display

**1)**

android:onClick="submitOrder";

**2)** 


public void submitOrder(View view){

      display(1);

}

**3)** 

private void display(int number){


       TextView quantityTextView = (TextView) findViewById(R.id.quantity_text_view);

        quantityTextView.setText("" + number);

}

**4)**

/**
 * This method displays the given price on the screen.
 */
private void displayPrice(int number) {
       TextView priceTextView = (TextView) findViewById(R.id.price_text_view);
       priceTextView.setText(NumberFormat.getCurrencyInstance().format(number));
}