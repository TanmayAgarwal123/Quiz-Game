# Quiz Game

A True/False trivia quiz that runs in the terminal, written in Python as an exercise in object-oriented design.

## How it plays

```
Q.1: Time on Computers is measured via the EPOX System. (True/False)?: false
You got it right!
...
You've completed the quiz
Your final score was: 9/12
```

Each question is asked in turn, your answer is checked, and the running score is shown. The final score prints when the question bank is exhausted.

## How it is built

| File | Role |
|---|---|
| `data.py` | The question bank: a list of dictionaries in the Open Trivia Database (opentdb.com) format, with the question text and `correct_answer` |
| `question_model.py` | `Question` class holding a question's `text` and `answer` |
| `quiz_brain.py` | `QuizBrain` class: tracks the question number and score, `still_has_questions()`, `next_question()` (prompts the user) and `check_answer()` |
| `main.py` | Builds `Question` objects from the data, hands them to `QuizBrain`, and loops until the quiz ends |

Separating the data, the model and the quiz logic means the question set can be replaced without touching the game code.

## Run it

```bash
git clone https://github.com/TanmayAgarwal123/Quiz-Game.git
cd Quiz-Game
python main.py
```

Python 3, no third-party packages.

## Use different questions

Generate a set of boolean questions at https://opentdb.com/api_config.php and paste the `results` list into `question_data` in `data.py`.

## License

See [LICENSE](LICENSE).
