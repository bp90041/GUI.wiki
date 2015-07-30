To create questions. you will use a .yml text format. Examples are included within the Github GUI folder.
You must adhere strictly to the format otherwise compilation errors will occur.

The format is as follows.
* videos: [Left, Right, Iso, Front]
* survey:
  * - question: "x?"
   *                  answer: ["a","b","c"]
   * type: "BUTTON"
  * - question: "y?"
   * answer: ["d","e","f"]
   * type: "RADIO"
  * - question: "z?"
   * answer: ["g","h","i"]
   * type: "CHECK"
  * - question: "v?"
   * answer: [1,6,2]
   * type: "SLIDER"

Specifically, each question must start with "space" "dash" "question:" "space" "your question"

It must then have "double spaces" "answer:" "space" "[answers, separated, by, commas]"

_ Note: Make sure questions and answers are within quotation marks_

Finally it must end with "double spaces" "type:" "TYPE IN ALL UPPERCASE"

The following types are supported: Radio Buttons (RADIO), Buttons (BUTTONS), Checkboxes (CHECK), Sliders (SLIDE), and Textboxes (TEXT)

For the slide type, the answer format is: [Smallest/first number value, Biggest/last number value, number increment]. In the above code, the slider's first number would be 1, the last would be 6, and the increment would be 2.