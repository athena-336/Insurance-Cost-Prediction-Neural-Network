# Medical Insurance Cost Prediction | 醫療保險費用預測模型

This project implements a neural network algorithm to predict individual medical insurance costs based on personal health factors. By analyzing gradients of input features, the model identifies key risk drivers and optimizes premium estimation using deep learning techniques.
本專案實作了一套類神經網路演算法，用於根據個人健康因子預測醫療保險費用。透過計算輸入特徵的梯度來判斷各因子（如年齡、BMI、抽菸習慣）的權重影響，並利用深度學習技術優化保費估算。

> **演算法課程專案 · New Learning Algorithm Final Project · 第九組**

---

## 🎯 Objective | 分析目標
The primary goal is to assess individual health risks and determine appropriate insurance premiums based on five key factors: **Age, Gender, BMI, Number of Children, and Smoking Status.** The model aims to achieve a high-precision prediction with a target error margin of less than 500.
核心目標是基於五大關鍵因子（年齡、性別、BMI、子女數量、是否抽菸）評估個人健康狀況並制定對應保費。模型旨在找出各因子的影響權重，並達成預測誤差小於 500 的學習目標。

---

## 🛠 Pipeline | 處理流程
1. **Problem Definition:** Assessing health risk factors to automate insurance premium pricing. / 問題定義：評估健康風險因子以實現自動化保費定價。
2. **Experimental Design:** Utilizing a dataset with 1,338 samples and a 7:3 Train/Test split. / 實驗設計：使用 1,338 筆樣本資料，並以 7:3 比例進行訓練與測試。
3. **Algorithm Implementation:** Building a customized neural network architecture. / 演算法實作：建構自定義類神經網路架構。
4. **Gradient Analysis:** Calculating gradients for each input to identify the most influential factors. / 權重分析：計算每個輸入因子的梯度，判斷影響程度。
5. **Model Evaluation:** Measuring performance using MSE Loss and absolute error distribution. / 模型評估：使用 MSE 損失函數與絕對誤差分佈評估實驗結果。

---

## 💻 Tech Stack | 技術棧
* **Programming Language:** Python / HTML (UI for Intro)
* **Model Parameters:**
  * **Hidden Nodes:** 11
  * **Learning Rate:** 10^-3
  * **Optimizer:** Adam
  * **Loss Function:** MSE (Mean Squared Error)
* **Learning Goal:** |Output - Target| < 500

---

## 📊 Key Findings | 核心洞察
* **Feature Importance:** Through gradient calculations, the model identified how factors like "Smoking Status" and "BMI" disproportionately affect the insurance cost compared to other variables. / 因子影響力：透過梯度計算，模型識別出「抽菸」與「BMI」對保費的影響權重顯著高於其他變數。
* **Optimization Performance:** Using the Adam optimizer and a hidden layer of 11 nodes, the model successfully converged to meet the predefined learning goals. / 優化表現：透過 Adam 優化器與 11 個隱藏層節點的配置，模型能有效收斂並達成預測目標。

---

## 👥 Team Members | 團隊成員
* **黃筠茜 (Athena Huang)**
* **楊鵑慈**

---

## 中文簡介
本專案為演算法課程之期末研究，旨在處理 AI 在保險科技（InsurTech）中的風險評估問題。我們開發了一套預測演算法，輸入個人健康指標，輸出的目標值為預期保費。除了預測功能外，專案核心在於透過梯度（Gradient）判斷各因子（年齡、性別、子女、BMI、抽菸）的權重，從而找出影響保費最關鍵的因素。實驗結果顯示，在設定 Learning Rate 為 10^-3 與使用 Adam 優化器的情況下，模型能有效擬合醫療保險數據。
