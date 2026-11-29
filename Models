from django.contrib import admin
from django.contrib.auth.models import User
from django.db import models


class Game(models.Model):

    user = models.ForeignKey(
        User, on_delete=models.CASCADE, verbose_name="Користувач"
    )

    max_wins = models.PositiveIntegerField("Перемог для виграшу", default=3)

    created_at = models.DateTimeField("Дата створення", auto_now_add=True)


    def __str__(self):
        return f"Гра #{self.pk} - {self.user.username}"

    @property
    @admin.display(description="Рахунок")
    def score(self):
        player_wins = self.rounds.filter(result="перемога").count()
        bot_wins = self.rounds.filter(result="поразка").count()
        return f"{player_wins} : {bot_wins}"

    @property
    @admin.display(boolean=True, description="Завершено")
    def is_finished(self):
        player_wins = self.rounds.filter(result="перемога").count()
        bot_wins = self.rounds.filter(result="поразка").count()
        return player_wins >= self.max_wins or bot_wins >= self.max_wins

    @property
    @admin.display(description="Кількість раундів")
    def rounds_count(self):
        return self.rounds.count()


class Round(models.Model):

    class Choice(models.TextChoices):
        rock = "камінь"
        scissors = "ножиці"
        paper = "папір"

    class Result(models.TextChoices):
        win = "перемога"
        lose = "поразка"
        draw = "нічия"

    game = models.ForeignKey(
        Game, on_delete=models.CASCADE, related_name="rounds", verbose_name="Гра"
    )

    user_choice = models.CharField(
        "Хід гравця", max_length=10, choices=Choice.choices
    )

    computer_choice = models.CharField(
        "Хід комп'ютера", max_length=10, choices=Choice.choices
    )

    result = models.CharField(
        "Результат", max_length=10, choices=Result.choices
    )

    created_at = models.DateTimeField("Дата раунду", auto_now_add=True)


    def __str__(self):
        return f"{self.get_user_choice_display()} vs {self.get_computer_choice_display()}"
