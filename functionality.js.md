Description of functionality:

First things first. Declare all global game variables.

```javascript
function setPlayerMoney(passPlayerMoney) {
```
"playerMoney" is a variable that gets passed from game to game by way of url parameters. While the game is played the variable value will be added and subtracted from based on the players decisions. These values will be stored in local storage throughout the process.

```javascript
function startGame() {
```
Fires on load. This function starts by choosing a random number between zero and the total number the object the "words" variable contains. Next, the index of the object selected is split() in to by the colon into "worDef[0]", which is the actual word to be defined and "wordDef[1]", which ends up being the definition of the selected word.We then break these value down so we can determine the length of the word in question. We do a "for loop" for each letter in the chosen word. Fore each letter we push a " ~ " into a list to hold the place of each character within the chosen word.

Last thing this function does is write the HTML line items which includes the "cheat" button. This toggles the answer if the player gives up. The definition of the chosen word is displayed. The list of " ~ ", which represents the user progress. The input for letter suggestions along with the "solve" input field and button.

```javascript
function showNum() {
```
This is the function that toggles the chosen word if the user gives up. First, it declares the user is "cheating." therefore, they will receive no winnings upon selecting the "Solve" button. Next, the button/chosen word toggle takes place while the input field named "solveWord" is populated with the chosen word.

```javascript
function verify() {
```
This function is built to determines if the letter in the "userGuess" field resides within the chosen word. Each letter of the chose word is compared to user guess by way of "for loop." While doing this it is important to force each compared letter to be in "lower case" to avoid any confusion. If the "letterSolved[i]" equals the user letter guess the holding " ~ " is replaced with the correct chosen letter. If the user queried a letter that does not reside in the "letterSolved", it is now placed within the "failedRequests" array and the appended to the 
"requestFailedHTML" string. For each item in the "failedRequests" array points will be deducted upon solving the problem. The "requestFailedHTML" will display which letter have failed for the user.

```javascript
function solve() {
```
First thing "solve()" does is count the number of items within the "failedRequests" array with a "for loop." For eac item in this array, points are taken off the complete score. Next, the status alert box is displayed. If the global "cheated"variable is true all winning are negated. Otherwise added, minus deductions. If the solvedWord field does not match our chosen word, or "wordPrep.toLowerCase()," we set the alert box to "alert-danger," which is bootstrap's red color while we send the message of the user loss. Last there is a three second delay before the game resets.



