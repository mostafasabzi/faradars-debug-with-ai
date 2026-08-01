# faradars-debug-with-ai
محاسبه‌گر بودجه ماهانه - پروژه عملی دوره «دیباگ کد با هوش مصنوعی» فرادرس. ابزار ساده برای محاسبه هزینه‌ها و مانده بودجه ماهانه (نسخه کنسولی و گرافیکی).

import tkinter as tk
from tkinter import messagebox

def calculate():
    try:
        budget = float(budget_entry.get())
        expenses_text = expenses_entry.get("1.0", tk.END).strip()

        if not expenses_text:
            messagebox.showwarning("Warning", "Please enter at least one expense.")
            return

        # تبدیل متن هزینه‌ها به لیست عدد
        expenses = [float(x.strip()) for x in expenses_text.split(",") if x.strip()]

        total = sum(expenses)
        remaining = budget - total

        # نمایش نتیجه
        result_text = f"Monthly Budget:   {budget:,.0f}\n"
        result_text += f"Total Expenses:   {total:,.0f}\n"
        result_text += f"{'-'*30}\n"

        if remaining >= 0:
            result_text += f"Remaining:        {remaining:,.0f}\n"
            result_text += "Status: Within budget ✅"
            result_label.config(fg="#2e7d32")  # سبز
        else:
            result_text += f"Over Budget:      {abs(remaining):,.0f}\n"
            result_text += "Status: Over budget ⚠️"
            result_label.config(fg="#c62828")  # قرمز

        result_label.config(text=result_text)

    except ValueError:
        messagebox.showerror("Error", "Please enter valid numbers.")


# ساخت پنجره اصلی
window = tk.Tk()
window.title("Monthly Budget Calculator")
window.geometry("450x520")
window.resizable(False, False)
window.configure(bg="#f5f5f5")

# عنوان
title = tk.Label(window, text="Monthly Budget Calculator", font=("Segoe UI", 16, "bold"), bg="#f5f5f5", fg="#1565c0")
title.pack(pady=15)

# بودجه
tk.Label(window, text="Monthly Budget:", font=("Segoe UI", 11), bg="#f5f5f5").pack(anchor="w", padx=30)
budget_entry = tk.Entry(window, font=("Segoe UI", 12), width=30, justify="center")
budget_entry.pack(pady=5)

# هزینه‌ها
tk.Label(window, text="Expenses (separate with comma):", font=("Segoe UI", 11), bg="#f5f5f5").pack(anchor="w", padx=30, pady=(15, 0))
expenses_entry = tk.Text(window, font=("Segoe UI", 11), width=35, height=5)
expenses_entry.pack(pady=5)

# دکمه محاسبه
calculate_btn = tk.Button(window, text="Calculate", font=("Segoe UI", 12, "bold"), bg="#1565c0", fg="white",
                          width=20, height=1, command=calculate)
calculate_btn.pack(pady=15)

# نتیجه
result_label = tk.Label(window, text="", font=("Segoe UI", 11), bg="#f5f5f5", justify="left")
result_label.pack(pady=10)

# راهنما
help_text = tk.Label(window, text="Example: 1200, 850, 430, 2100", font=("Segoe UI", 9), bg="#f5f5f5", fg="#757575")
help_text.pack(side="bottom", pady=10)

window.mainloop()
