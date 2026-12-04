import json
from datetime import date, timedelta
from pathlib import Path

FILE = Path("habits.json")


def load_data():
    if FILE.exists():
        try:
            return json.loads(FILE.read_text(encoding="utf-8"))
        except (json.JSONDecodeError, OSError):
            print("خطا در خواندن اطلاعات.")
    return {}


def save_data(data):
    FILE.write_text(
        json.dumps(data, ensure_ascii=False, indent=2),
        encoding="utf-8"
    )


def add_habit(data):
    name = input("نام عادت جدید: ").strip()

    if not name:
        print("نام عادت نمی‌تواند خالی باشد.")
        return

    if name in data:
        print("این عادت قبلاً ثبت شده است.")
        return

    data[name] = []
    save_data(data)
    print("عادت اضافه شد.")


def complete_habit(data):
    if not data:
        print("هنوز عادتی ثبت نشده است.")
        return

    for index, name in enumerate(data, 1):
        print(f"{index}. {name}")

    try:
        choice = int(input("شماره عادت: "))
        name = list(data)[choice - 1]
    except (ValueError, IndexError):
        print("انتخاب نامعتبر است.")
        return

    today = date.today().isoformat()

    if today in data[name]:
        print("این عادت امروز انجام شده است.")
        return

    data[name].append(today)
    save_data(data)
    print("آفرین! عادت امروز ثبت شد.")


def calculate_streak(records):
    days = set(records)
    current = date.today()
    streak = 0

    while current.isoformat() in days:
        streak += 1
        current -= timedelta(days=1)

    return streak


def show_report(data):
    if not data:
        print("هنوز عادتی ثبت نشده است.")
        return

    print("\n--- گزارش عادت‌ها ---")

    for name, records in data.items():
        streak = calculate_streak(records)
        print(f"{name}:")
        print(f"  مجموع دفعات انجام: {len(records)}")
        print(f"  روزهای متوالی فعلی: {streak}")


def main():
    data = load_data()

    while True:
        print("\n1. افزودن عادت")
        print("2. ثبت انجام عادت")
        print("3. گزارش عادت‌ها")
        print("4. خروج")

        choice = input("انتخاب: ").strip()

        if choice == "1":
            add_habit(data)
        elif choice == "2":
            complete_habit(data)
        elif choice == "3":
            show_report(data)
        elif choice == "4":
            break
        else:
            print("گزینه نامعتبر است.")


if __name__ == "__main__":
    main()
