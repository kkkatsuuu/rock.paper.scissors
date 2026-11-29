from django.contrib import admin
from django.contrib.auth.models import Group

from .models import Game, Round


class RoundInline(admin.TabularInline):

    model = Round
    extra = 0


class GameAdmin(admin.ModelAdmin):

    list_display = ("user", "max_wins", "score", "rounds_count", "is_finished", "created_at")

    list_filter = ("user",)

    search_fields = ("user__username",)

    inlines = [RoundInline]

    date_hierarchy = "created_at"

    def get_queryset(self, request):
        queryset = super().get_queryset(request)
        return queryset.prefetch_related("rounds")


admin.site.register(Game, GameAdmin)

admin.site.unregister(Group)
