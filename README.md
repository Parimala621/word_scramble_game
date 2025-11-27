import wx
import random
import os

# Word categories
Dict = {
    "Fruits_Foods": ["apple", "banana", "pizza", "burger", "carrot", "mango", "grape", "bread", "cheese", "salad"],
    "Animals": ["tiger", "elephant", "giraffe", "lion", "zebra", "kangaroo", "panda", "rabbit", "monkey", "dolphin"],
    "Places": ["school", "library", "hospital", "airport", "museum", "stadium", "beach", "mountain", "desert", "forest"],
    "Objects": ["phone", "laptop", "bottle", "chair", "table", "mirror", "clock", "camera", "pen", "notebook"],
    "Actions": ["run", "jump", "swim", "dance", "sing", "write", "read", "laugh", "think", "play"],
    "Adjectives": ["happy", "sad", "angry", "bright", "dark", "cold", "hot", "fast", "slow", "quiet"],
    "Nature": ["rain", "snow", "wind", "storm", "cloud", "sun", "moon", "star", "river", "ocean"],
    "Technology": ["robot", "engine", "network", "server", "browser", "keyboard", "screen", "software", "database", "code"],
    "Miscellaneous": ["magic", "dream", "puzzle", "game", "story", "music", "color", "shape", "number", "letter"]
}

words = sum(Dict.values(), [])

def scramble_word(word):
    return ''.join(random.sample(word, len(word)))

class WordScrambleFrame(wx.Frame):
    def __init__(self):
        super().__init__(None, title="Word Scramble Game", size=(520, 480))
        panel = wx.Panel(self)

        self.panel = panel
        self.init_game_state()

        # UI Elements
        wx.StaticText(panel, label="Player Name:", pos=(20, 20))
        self.name_box = wx.TextCtrl(panel, pos=(120, 20), size=(200, -1))
        wx.StaticText(panel, label="Unscramble this word:", pos=(20, 60))
        self.scrambled_label = wx.StaticText(panel, label=self.scrambled, pos=(200, 60))
        self.timer_label = wx.StaticText(panel, label="Time Left: 20s", pos=(350, 60))
        self.input_box = wx.TextCtrl(panel, pos=(20, 100), size=(200, -1))
        self.submit_btn = wx.Button(panel, label="Submit", pos=(230, 100))
        self.give_up_btn = wx.Button(panel, label="Give Up", pos=(320, 100))
        self.result_label = wx.StaticText(panel, label="", pos=(20, 140))
        self.category_label = wx.StaticText(panel, label="", pos=(20, 170))
        self.score_label = wx.StaticText(panel, label="Score: 0", pos=(20, 200))
        self.next_btn = wx.Button(panel, label="Next Word", pos=(20, 240))
        self.summary_btn = wx.Button(panel, label="Game Summary", pos=(150, 240))
        self.restart_btn = wx.Button(panel, label="Restart Game", pos=(300, 240))
        self.leaderboard_btn = wx.Button(panel, label="Show Leaderboard", pos=(180, 280))

        # Timer setup
        self.timer = wx.Timer(self)
        self.Bind(wx.EVT_TIMER, self.on_timer, self.timer)
        self.time_left = 20
        self.timer.Start(1000)

        # Bindings
        self.submit_btn.Bind(wx.EVT_BUTTON, self.check_answer)
        self.give_up_btn.Bind(wx.EVT_BUTTON, self.give_up)
        self.next_btn.Bind(wx.EVT_BUTTON, self.next_word)
        self.summary_btn.Bind(wx.EVT_BUTTON, self.show_summary)
        self.restart_btn.Bind(wx.EVT_BUTTON, self.restart_game)
        self.leaderboard_btn.Bind(wx.EVT_BUTTON, self.show_leaderboard)

    def init_game_state(self):
        self.score = 0
        self.attempted = 0
        self.give_up_count = 0
        self.used_words = random.sample(words, len(words))
        self.index = 0
        self.original = self.used_words[self.index]
        self.scrambled = scramble_word(self.original)
        self.time_left = 20

    def check_answer(self, event):
        guess = self.input_box.GetValue().strip().lower()
        if guess == self.original:
            self.score += 1
            self.attempted += 1
            self.result_label.SetLabel("✅ Correct!")
            self.score_label.SetLabel(f"Score: {self.score}")
            self.category_label.SetLabel("")
            self.next_word(None)
        else:
            self.result_label.SetLabel("❌ Try again!")
            for key, values in Dict.items():
                if self.original in values:
                    self.category_label.SetLabel(f"Hint: Category is {key}")
                    break

    def give_up(self, event):
        self.give_up_count += 1
        self.attempted += 1
        self.result_label.SetLabel(f"❌ You gave up! The word was: {self.original}")
        self.category_label.SetLabel("")
        self.score_label.SetLabel(f"Score: {self.score}")
        wx.CallLater(1500, self.next_word, None)  # Wait 1.5 seconds, then go to next word
    def next_word(self, event):
        self.index += 1
        if self.index < len(self.used_words):
            self.original = self.used_words[self.index]
            self.scrambled = scramble_word(self.original)
            self.scrambled_label.SetLabel(self.scrambled)
            self.input_box.SetValue("")
            self.result_label.SetLabel("")
            self.category_label.SetLabel("")
            self.time_left = 20
            self.timer_label.SetLabel("Time Left: 20s")
        else:
            self.scrambled_label.SetLabel("Game Over!")
            self.result_label.SetLabel("🎉 You've completed all words!")
            self.input_box.Disable()
            self.submit_btn.Disable()
            self.give_up_btn.Disable()
            self.next_btn.Disable()
            self.timer.Stop()

    def on_timer(self, event):
        self.time_left -= 1
        self.timer_label.SetLabel(f"Time Left: {self.time_left}s")
        if self.time_left <= 0:
            self.give_up_count += 1
            self.attempted += 1
            self.result_label.SetLabel(f"⏰ Time's up! The word was: {self.original}")
            self.next_word(None)

    def show_summary(self, event):
        if self.attempted == 0:
            wx.MessageBox("No words attempted yet!", "Game Summary", wx.OK | wx.ICON_INFORMATION)
            return

        percentage = (self.score / self.attempted) * 100
        if percentage == 100:
            message = "🎉 You won! Cracked all the answers!"
        elif percentage >= 80:
            message = "GOOD! GO TO THE NEXT LEVEL"
        elif percentage >= 50:
            message = "🙂 Good effort!"
        elif percentage >= 20:
            message = "💪 Keep practicing!"
        else:
            message = "DONT WORRY! DO AGAIN, DON'T GIVE UP..."

        summary = (
            f"📊 Game Summary:\n\n"
            f"Total Words Attempted: {self.attempted}\n"
            f"Correct Answers: {self.score}\n"
            f"Words Given Up: {self.give_up_count}\n"
            f"Score Percentage: {percentage:.2f}%\n\n"
            f"{message}"
        )

        wx.MessageBox(summary, "Game Summary", wx.OK | wx.ICON_INFORMATION)
        self.save_to_leaderboard()

    def restart_game(self, event):
        self.init_game_state()
        self.scrambled_label.SetLabel(self.scrambled)
        self.input_box.SetValue("")
        self.input_box.Enable()
        self.submit_btn.Enable()
        self.give_up_btn.Enable()
        self.next_btn.Enable()
        self.result_label.SetLabel("")
        self.category_label.SetLabel("")
        self.score_label.SetLabel("Score: 0")
        self.timer.Start(1000)
        self.timer_label.SetLabel("Time Left: 20s")

    def save_to_leaderboard(self):
        name = self.name_box.GetValue().strip() or "Anonymous"
        with open("leaderboard.txt", "a") as file:
            file.write(f"{name},{self.score},{self.attempted}\n")

    def show_leaderboard(self, event):
        if not os.path.exists("leaderboard.txt"):
            wx.MessageBox("No leaderboard data yet!", "Leaderboard", wx.OK | wx.ICON_INFORMATION)
            return

        with open("leaderboard.txt", "r") as file:
            entries = [line.strip().split(",") for line in file.readlines()]
            entries
if __name__ == "__main__":
    app = wx.App(False)
    frame = WordScrambleFrame()
    frame.Show()
    app.MainLoop()