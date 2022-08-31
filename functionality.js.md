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


```javascript
function solve() {
```



