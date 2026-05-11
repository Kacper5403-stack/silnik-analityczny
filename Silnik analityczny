import pandas as pd
import numpy as np
import io
import matplotlib
import matplotlib.pyplot as plt
import streamlit as st

# ==========================================
# ROZWIĄZANIE BŁĘDU MACOSA ("NSWindow...")
# ==========================================
matplotlib.use('Agg')

# ==========================================
# KONFIGURACJA STRONY I PRAWDZIWY CSS
# ==========================================
st.set_page_config(page_title="Silnik Analityczny PRO", layout="wide", page_icon="📈")

st.markdown("""
<style>
    .block-container {
        padding-top: 2rem;
        padding-bottom: 2rem;
    }
    h1, h2, h3, h4 {
        font-family: 'Helvetica Neue', sans-serif;
        color: #111827;
    }
    .stPlotlyChart, [data-testid="stImage"] {
        border-radius: 10px;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    }
</style>
""", unsafe_allow_html=True)


# ==========================================
# SŁOWNIK WIEDZY (WZORY I INTERPRETACJE)
# ==========================================
METRICS_INFO = {
    'Przychody ogółem': {
        'wzor': 'Suma wszystkich przychodów ze sprzedaży i zrównanych z nimi.',
        'przedzialy': 'Im wyższe i stabilniej rosnące, tym lepiej (rozwój biznesu).',
        'cel': 'Pokazuje faktyczną skalę działalności firmy i jej zdolność do generowania obrotu.'
    },
    'Zysk z działalności operacyjnej': {
        'wzor': 'Przychody netto ze sprzedaży – Koszty działalności operacyjnej.',
        'przedzialy': 'Wartości > 0 to zysk. Wartości < 0 to strata. Im wyższy, tym wyższa efektywność podstawowego biznesu.',
        'cel': 'Mierzy zyskowność firmy z jej głównej, faktycznej działalności (tzw. EBIT), ignorując koszty kredytów i podatki.'
    },
    'Wskaźnik bieżącej płynności (WBP)': {
        'wzor': 'Aktywa Obrotowe / Zobowiązania Krótkoterminowe',
        'przedzialy': '< 1.0 (zagrożenie utratą płynności), 1.2 - 2.0 (poziom optymalny), > 2.0 (nadpłynność, nieefektywne zamrażanie gotówki).',
        'cel': 'Ocena zdolności firmy do spłaty swoich bieżących (krótkoterminowych) rachunków i długów z wykorzystaniem całego majątku płynnego.'
    },
    'Wskaźnik szybkiej płynności (WSP)': {
        'wzor': '(Aktywa Obrotowe - Zapasy) / Zobowiązania Krótkoterminowe',
        'przedzialy': '< 1.0 (ryzyko zatorów), ok. 1.0 - 1.2 (bezpieczeństwo).',
        'cel': 'Sprawdzenie, czy firma spłaci krótkie długi, jeśli nagle nie udałoby się jej sprzedać żadnego towaru z magazynu (zapasów).'
    },
    'Wskaźnik natychmiastowej płynności (WNP)': {
        'wzor': 'Środki Pieniężne / Zobowiązania Krótkoterminowe',
        'przedzialy': 'Ok. 0.1 - 0.2 to bezpieczny bufor gotówkowy. Znacznie powyżej 0.2 to trzymanie "leniwej" gotówki na kontach.',
        'cel': 'Pokazuje, jaką część natychmiastowych długów firma może spłacić gotówką, którą w tym momencie ma na koncie bankowym.'
    },
    'Cykl obrotu zapasami w dniach (COZ)': {
        'wzor': '(Zapasy * 365) / Przychody',
        'przedzialy': 'Zależy od branży. Dla handlu: im krótszy (mniej dni), tym lepiej. Bardzo długi cykl to mrożenie gotówki i ryzyko przeterminowania towaru.',
        'cel': 'Mierzy, ile średnio dni mija od momentu przyjęcia towaru do magazynu do momentu jego sprzedania klientowi.'
    },
    'Cykl konwersji gotówki (CKG) [Dni]': {
        'wzor': 'Cykl zapasów + Cykl należności - Cykl zobowiązań',
        'przedzialy': 'Im mniejszy (nawet ujemny), tym lepiej. Wartość ujemna oznacza, że firma finansuje się z pieniędzy dostawców.',
        'cel': 'Pokazuje, jak długo własna gotówka firmy jest "zamrożona" w procesie kupna-sprzedaży-zapłaty.'
    },
    'Wskaźnik wydajności gotówkowej sprzedaży (WWGS)': {
        'wzor': 'Przepływy pieniężne operacyjne / Przychody ze sprzedaży',
        'przedzialy': '> 0 (firma generuje żywą gotówkę ze sprzedaży). < 0 (firma notuje przychody, ale klienci nie płacą lub koszty gotówkowe są zbyt wysokie).',
        'cel': 'Sprawdza "jakość" przychodów – czy księgowa sprzedaż faktycznie przekłada się na realne wpłaty gotówki na konto.'
    },
    'Marża brutto na sprzedaży (%)': {
        'wzor': '(Zysk brutto ze sprzedaży / Przychody) * 100%',
        'przedzialy': 'Im wyższa, tym wyższa siła marki (np. > 50% w odzieży to bardzo dobry wynik). Spadek oznacza zwykle wojny cenowe lub rosnące koszty produkcji.',
        'cel': 'Pokazuje, ile % zostaje w firmie po potrąceniu bezpośrednich kosztów wytworzenia/zakupu towaru, przed odliczeniem reszty kosztów.'
    },
    'Rentowność sprzedaży (ROS) (%)': {
        'wzor': '(Zysk Netto / Przychody) * 100%',
        'przedzialy': '> 0% to zysk, < 0% to strata na sprzedaży. Wyniki rzędu 5-10% to stabilna zyskowność.',
        'cel': 'Mówi wprost: "Ile groszy czystego zysku netto zostaje firmie w kieszeni z każdej złotówki wydanej przez klienta".'
    },
    'Rentowność aktywów (ROA) (%)': {
        'wzor': '(Zysk Netto / Aktywa Ogółem) * 100%',
        'przedzialy': 'Im wyższe, tym lepiej. Standardowo powyżej stóp wolnych od ryzyka (np. 5-7%).',
        'cel': 'Pokazuje, jak sprawnie zarząd firmy wykorzystuje CAŁY posiadany majątek (maszyny, patenty, gotówkę) do generowania zysku.'
    },
    'Rentowność kapitału własnego (ROE) (%)': {
        'wzor': '(Zysk Netto / Kapitał Własny) * 100%',
        'przedzialy': 'Kluczowe dla akcjonariuszy. Wyniki > 10-15% uznaje się za bardzo dobre. Wyniki < inflacji zniechęcają inwestorów.',
        'cel': 'Najważniejszy wskaźnik inwestora. Pokazuje, ile % zwrotu rocznie wygenerowała firma z pieniędzy włożonych w nią przez właścicieli.'
    },
    'Marża operacyjna (EBIT) (%)': {
        'wzor': '(Zysk operacyjny / Przychody) * 100%',
        'przedzialy': 'Wysoka (>10%) świadczy o bardzo rentownym modelu biznesowym. Wartości ujemne to kryzys operacyjny.',
        'cel': 'Ocenia rentowność samej, czystej operacji handlowej firmy, wyłączając wpływ polityki podatkowej i zaciągniętych kredytów.'
    },
    'Marża EBITDA (%)': {
        'wzor': '((EBIT + Amortyzacja) / Przychody) * 100%',
        'przedzialy': 'Zwykle jest o kilka punktów procentowych wyższa niż marża EBIT. Jest kluczowa przy wycenach spółek giełdowych.',
        'cel': 'Pokazuje rentowność opartą na zysku najbardziej zbliżonym do przepływów gotówkowych (amortyzacja nie jest wydatkiem pieniężnym).'
    },
    'ROCE (Kapitał zaangażowany) (%)': {
        'wzor': '(Zysk Operacyjny / (Aktywa - Zobowiązania Bieżące)) * 100%',
        'przedzialy': 'Powinien być wyższy od średniego kosztu pozyskania kapitału (WACC). Wyniki powyżej 12-15% są wybitne.',
        'cel': 'Mierzy zyskowność kapitału stałego (własnego oraz długoterminowych kredytów) zaangażowanego w biznes.'
    },
    'Wskaźnik ogólnego zadłużenia': {
        'wzor': 'Zobowiązania Ogółem / Aktywa Ogółem',
        'przedzialy': '< 0.5 (bezpieczeństwo finansowe), ok. 0.5 - 0.65 (standard), > 0.7 (wysokie ryzyko zadłużenia, tzw. lewar finansowy).',
        'cel': 'Ocena struktury finansowania. Pokazuje, w ilu procentach majątek firmy został sfinansowany z obcych pieniędzy (długów).'
    },
    'Wskaźnik samofinansowania': {
        'wzor': 'Kapitał Własny / Aktywa Ogółem',
        'przedzialy': '> 0.5 to firma niezależna i bezpieczna. Wyniki rzędu 0.2 to potężne uzależnienie od banków.',
        'cel': 'Jest odwrotnością zadłużenia. Pokazuje samodzielność i niezależność finansową firmy od wierzycieli zewnętrznych.'
    },
    'Struktura aktywów (SA)': {
        'wzor': 'Aktywa Trwałe / Aktywa Obrotowe',
        'przedzialy': '> 1 (majątek "ciężki", np. fabryki). < 1 (majątek elastyczny, np. e-commerce).',
        'cel': 'Charakteryzuje elastyczność majątku. W handlu detalicznym (np. odzież) przeważnie aktywa obrotowe są wyższe od trwałych.'
    },
    'Wskaźnik pokrycia zapasów kapitałem prac. (WPZKP)': {
        'wzor': 'Kapitał Obrotowy Netto / Zapasy',
        'przedzialy': 'Idealnie = 1.0 (zapasy w pełni sfinansowane bezpiecznym kapitałem). < 1.0 oznacza, że zapasy są kupowane na krótki, "gorący" kredyt.',
        'cel': 'Pokazuje, czy najbardziej ryzykowna część majątku płynnego (towar) ma bezpieczne finansowanie długoterminowe.'
    },
    'Udział zapasów w aktywach obrotowych (%)': {
        'wzor': '(Zapasy / Aktywa obrotowe) * 100%',
        'przedzialy': 'W handlu wysoki (np. 50-70%). Ale uwaga: drastyczny wzrost roku do roku zwiastuje zaleganie niesprzedanego towaru.',
        'cel': 'Mierzy, jak duża część "płynnego" majątku firmy to tak naprawdę najtrudniej zamienialny na gotówkę towar.'
    },
    'Złota Reguła Bilansowa (x)': {
        'wzor': 'Kapitał Własny / Aktywa Trwałe',
        'przedzialy': '> 1.0 (Złota zasada spełniona - stabilność finansowa). < 1.0 (Reguła złamana - ryzyko płynności długoterminowej).',
        'cel': 'Sprawdza żelazną zasadę finansów: "Najtrwalszy majątek (budynki, patenty) powinien być finansowany najbezpieczniejszym pieniądzem (własnym)".'
    },
    'Dynamika przychodów r/r (%)': {
        'wzor': '((Przychody roku bieżącego / Przychody roku ubiegłego) - 1) * 100%',
        'przedzialy': '> 0% (rozwój, zdobywanie rynku). < 0% (kurczenie się skali biznesu). Idealnie, gdy dynamika rośnie szybciej niż inflacja.',
        'cel': 'Najprostszy, a zarazem kluczowy wskaźnik pokazujący, jak szybko spółka się rozwija i jak rośnie popyt na jej usługi.'
    },
    'Wskaźnik rotacji aktywów (x)': {
        'wzor': 'Przychody ze sprzedaży / Aktywa ogółem',
        'przedzialy': 'Im wyższy (np. > 1.5 w handlu), tym mniejszego majątku firma potrzebuje do generowania dużej sprzedaży (np. dobre działanie e-commerce).',
        'cel': 'Mierzy obrotność majątku (jeden ze składników modelu Du Ponta).'
    },
    'Mnożnik kapitału własnego (x)': {
        'wzor': 'Aktywa Ogółem / Kapitał Własny',
        'przedzialy': 'Typowo ok. 2.0. Powyżej 3.0 oznacza tzw. wysoką dźwignię finansową – ogromny lewar z kapitałów obcych.',
        'cel': 'Pokazuje, ile razy "napompowany" kredytami jest majątek firmy względem bazy kapitału właścicieli (składnik modelu Du Ponta).'
    },
    'Z-Score (Altman)': {
        'wzor': 'Suma 4 zważonych wskaźników płynnościowych i zyskowności (Model E. Altmana na rynki Emerging Markets).',
        'przedzialy': '> 2.6 (Strefa bezpieczna, firma w pełni zdrowa). 1.1 - 2.6 (Strefa szara, należy zachować ostrożność). < 1.1 (Zagrożenie bankructwem).',
        'cel': 'System wczesnego ostrzegania przed upadłością. To tzw. "Analiza Syntetyczna", pozwalająca ocenić kondycję firmy jedną oceną punktową.'
    }
}
# ==========================================

class AdvancedFinancialEngine:
    def __init__(self):
        self.raw_data = pd.DataFrame()
        self.kpi_data = pd.DataFrame()

    def load_emis_file_from_upload(self, uploaded_file):
        try:
            content = uploaded_file.getvalue().decode('utf-8')
        except UnicodeDecodeError:
            try:
                content = uploaded_file.getvalue().decode('cp1250')
            except Exception:
                return False
        except Exception:
            return False

        lines = content.splitlines()

        company_name = "Nieznana"
        for i in range(min(15, len(lines))):
            if any(x in lines[i] for x in ["(Polska)", "(Niderlandy)", "Sp. z o.o.", "S.A."]):
                parts = lines[i].split(',')
                if len(parts) > 0 and parts[0].strip() != '':
                    company_name = parts[0].strip()
                    break

        header_idx = None
        for i, line in enumerate(lines):
            if "Rachunek zysków i strat" in line:
                header_idx = i
                break

        if header_idx is None:
            return False

        try:
            df = pd.read_csv(io.StringIO(content), skiprows=header_idx, sep=',', engine='c')
            if len(df.columns) < 2:
                df = pd.read_csv(io.StringIO(content), skiprows=header_idx, sep=';', engine='c')
        except Exception:
            return False

        cols = df.columns.tolist()
        df_metrics = df.rename(columns={cols[0]: 'Wskaznik'})
        cols_to_melt = [str(c) for c in cols[1:] if str(c).strip().isdigit() and len(str(c).strip()) == 4]
        
        df_metrics = df_metrics.dropna(subset=['Wskaznik'])
        df_metrics['Wskaznik'] = df_metrics['Wskaznik'].astype(str).str.strip().str.replace('\u00A0', ' ')

        df_melted = df_metrics.melt(id_vars=['Wskaznik'], value_vars=cols_to_melt, var_name='Rok', value_name='Wartosc')
        df_melted['Rok'] = df_melted['Rok'].str.strip()
        
        df_melted['Wartosc'] = df_melted['Wartosc'].astype(str).str.replace(r'\s+', '', regex=True).str.replace(',', '.')
        df_melted['Wartosc'] = pd.to_numeric(df_melted['Wartosc'], errors='coerce')
        df_melted = df_melted.dropna(subset=['Wartosc'])
        df_melted.insert(0, 'Firma', company_name)

        self.raw_data = pd.concat([self.raw_data, df_melted], ignore_index=True)
        return True

    def calculate_indicators(self):
        if self.raw_data.empty:
            return False

        pivot = self.raw_data.pivot_table(index=['Firma', 'Rok'], columns='Wskaznik', values='Wartosc').reset_index()

        if 'Należności Handlowe i Inne' in pivot.columns and 'Należności Handlowe' not in pivot.columns:
            pivot['Należności Handlowe'] = pivot['Należności Handlowe i Inne']
        if 'Zobowiązania Handlowe i Inne' in pivot.columns and 'Zobowiązania Handlowe' not in pivot.columns:
            pivot['Zobowiązania Handlowe'] = pivot['Zobowiązania Handlowe i Inne']

        req_cols = [
            'Przychody ogółem', 'Zysk netto (strata netto)', 'Kapitał własny ogółem', 
            'Aktywa ogółem', 'Aktywa obrotowe', 'Zobowiązania Krótkoterminowe', 
            'Zapasy', 'Zobowiązania Handlowe', 'Należności Handlowe', 'Aktywa trwałe',
            'Zysk z działalności operacyjnej', 'Zobowiązania Ogółem', 'Gotówka i ekwiwalenty',
            'Przepływy środków pieniężnych z działalności operacyjnej',
            'Przepływy środków pieniężnych z działalności inwestycyjnej',
            'Przepływy środków pieniężnych z działalności finansowej',
            'Zysk brutto ze sprzedaży', 'Amortyzacja'
        ]
        
        for col in req_cols:
            if col not in pivot.columns:
                pivot[col] = np.nan

        pivot = pivot.sort_values(by=['Firma', 'Rok'])

        pivot['Wskaźnik bieżącej płynności (WBP)'] = pivot['Aktywa obrotowe'] / pivot['Zobowiązania Krótkoterminowe']
        pivot['Wskaźnik szybkiej płynności (WSP)'] = (pivot['Aktywa obrotowe'] - pivot['Zapasy']) / pivot['Zobowiązania Krótkoterminowe']
        pivot['Wskaźnik natychmiastowej płynności (WNP)'] = pivot['Gotówka i ekwiwalenty'] / pivot['Zobowiązania Krótkoterminowe']
        pivot['Cykl obrotu zapasami w dniach (COZ)'] = (pivot['Zapasy'] * 365) / pivot['Przychody ogółem']
        pivot['Cykl obrotu należnościami w dniach (CON)'] = (pivot['Należności Handlowe'] * 365) / pivot['Przychody ogółem']
        pivot['Cykl obrotu zobowiązaniami w dniach (COZob)'] = (pivot['Zobowiązania Handlowe'] * 365) / pivot['Przychody ogółem']
        pivot['Cykl konwersji gotówki (CKG) [Dni]'] = pivot['Cykl obrotu zapasami w dniach (COZ)'] + pivot['Cykl obrotu należnościami w dniach (CON)'] - pivot['Cykl obrotu zobowiązaniami w dniach (COZob)']
        pivot['Wskaźnik wydajności gotówkowej sprzedaży (WWGS)'] = pivot['Przepływy środków pieniężnych z działalności operacyjnej'] / pivot['Przychody ogółem']
        
        pivot['Marża brutto na sprzedaży (%)'] = (pivot['Zysk brutto ze sprzedaży'] / pivot['Przychody ogółem']) * 100
        pivot['Rentowność sprzedaży (ROS) (%)'] = (pivot['Zysk netto (strata netto)'] / pivot['Przychody ogółem']) * 100
        pivot['Rentowność aktywów (ROA) (%)'] = (pivot['Zysk netto (strata netto)'] / pivot['Aktywa ogółem']) * 100
        pivot['Rentowność kapitału własnego (ROE) (%)'] = (pivot['Zysk netto (strata netto)'] / pivot['Kapitał własny ogółem']) * 100
        pivot['Marża operacyjna (EBIT) (%)'] = (pivot['Zysk z działalności operacyjnej'] / pivot['Przychody ogółem']) * 100
        pivot['Marża EBITDA (%)'] = ((pivot['Zysk z działalności operacyjnej'] + pivot['Amortyzacja'].fillna(0).abs()) / pivot['Przychody ogółem']) * 100
        pivot['ROCE (Kapitał zaangażowany) (%)'] = (pivot['Zysk z działalności operacyjnej'] / (pivot['Aktywa ogółem'] - pivot['Zobowiązania Krótkoterminowe'])) * 100
        
        pivot['Wskaźnik samofinansowania'] = pivot['Kapitał własny ogółem'] / pivot['Aktywa ogółem']
        pivot['Wskaźnik ogólnego zadłużenia'] = pivot['Zobowiązania Ogółem'] / pivot['Aktywa ogółem']
        pivot['Struktura aktywów (SA)'] = pivot['Aktywa trwałe'] / pivot['Aktywa obrotowe']
        pivot['Kapitał obrotowy netto'] = pivot['Aktywa obrotowe'] - pivot['Zobowiązania Krótkoterminowe']
        pivot['Wskaźnik pokrycia zapasów kapitałem prac. (WPZKP)'] = pivot['Kapitał obrotowy netto'] / pivot['Zapasy']
        pivot['Udział zapasów w aktywach obrotowych (%)'] = (pivot['Zapasy'] / pivot['Aktywa obrotowe']) * 100
        pivot['Złota Reguła Bilansowa (x)'] = pivot['Kapitał własny ogółem'] / pivot['Aktywa trwałe']
        
        pivot['Wskaźnik rotacji aktywów (x)'] = pivot['Przychody ogółem'] / pivot['Aktywa ogółem']
        pivot['Mnożnik kapitału własnego (x)'] = pivot['Aktywa ogółem'] / pivot['Kapitał własny ogółem']
        pivot['Dynamika przychodów r/r (%)'] = pivot.groupby('Firma')['Przychody ogółem'].pct_change() * 100

        x1 = pivot['Kapitał obrotowy netto'] / pivot['Aktywa ogółem']
        x2 = pivot['Zysk netto (strata netto)'] / pivot['Aktywa ogółem']
        x3 = pivot['Zysk z działalności operacyjnej'] / pivot['Aktywa ogółem']
        x4 = pivot['Kapitał własny ogółem'] / pivot['Zobowiązania Ogółem']
        pivot['Z-Score (Altman)'] = 6.56 * x1 + 3.26 * x2 + 6.72 * x3 + 1.05 * x4

        kpi_cols = [
            'Przychody ogółem', 'Zysk z działalności operacyjnej',
            'Wskaźnik bieżącej płynności (WBP)', 'Wskaźnik szybkiej płynności (WSP)', 
            'Wskaźnik natychmiastowej płynności (WNP)', 'Cykl obrotu zapasami w dniach (COZ)', 
            'Cykl konwersji gotówki (CKG) [Dni]', 'Wskaźnik wydajności gotówkowej sprzedaży (WWGS)',
            'Marża brutto na sprzedaży (%)', 'Rentowność sprzedaży (ROS) (%)', 
            'Rentowność aktywów (ROA) (%)', 'Rentowność kapitału własnego (ROE) (%)', 
            'Marża operacyjna (EBIT) (%)', 'Marża EBITDA (%)', 'ROCE (Kapitał zaangażowany) (%)',
            'Wskaźnik samofinansowania', 'Wskaźnik ogólnego zadłużenia', 'Struktura aktywów (SA)', 
            'Wskaźnik pokrycia zapasów kapitałem prac. (WPZKP)', 'Udział zapasów w aktywach obrotowych (%)',
            'Złota Reguła Bilansowa (x)',
            'Wskaźnik rotacji aktywów (x)', 'Mnożnik kapitału własnego (x)', 'Z-Score (Altman)',
            'Dynamika przychodów r/r (%)',
            'Przepływy środków pieniężnych z działalności operacyjnej',
            'Przepływy środków pieniężnych z działalności inwestycyjnej',
            'Przepływy środków pieniężnych z działalności finansowej'
        ]
        
        self.kpi_data = pivot[['Firma', 'Rok'] + kpi_cols].melt(id_vars=['Firma', 'Rok'], var_name='Wskaznik', value_name='Wartosc')
        self.kpi_data.replace([np.inf, -np.inf], np.nan, inplace=True)
        self.kpi_data = self.kpi_data.dropna(subset=['Wartosc'])
        return not self.kpi_data.empty

    def get_comparison_data(self, company1_name, company2_name, metric, year):
        if self.kpi_data.empty:
            return "Brak", "Brak", "Brak"
            
        df_filtered = self.kpi_data[(self.kpi_data['Wskaznik'] == metric) & (self.kpi_data['Rok'] == str(year))]
        
        if df_filtered.empty:
            return "Brak", "Brak", "Brak"
            
        c1_val = df_filtered[df_filtered['Firma'] == company1_name]['Wartosc'].values
        c2_val = df_filtered[df_filtered['Firma'] == company2_name]['Wartosc'].values
        
        sector_avg = df_filtered['Wartosc'].mean()

        v1 = f"{c1_val[0]:.2f}" if len(c1_val) > 0 else "Brak"
        v2 = f"{c2_val[0]:.2f}" if len(c2_val) > 0 else "Brak"
        v3 = f"{sector_avg:.2f}" if not np.isnan(sector_avg) else "Brak"
        
        return v1, v2, v3

    def get_altman_ranking(self, year):
        if self.kpi_data.empty:
            return pd.DataFrame()
            
        df_filtered = self.kpi_data[(self.kpi_data['Wskaznik'] == 'Z-Score (Altman)') & (self.kpi_data['Rok'] == str(year))]
        return df_filtered[['Firma', 'Wartosc']].sort_values(by='Wartosc', ascending=False)


# ==========================================
# 2. FUNKCJE RENDERUJĄCE ZAKŁADKI (UI)
# ==========================================
def get_y_axis_label(wskaznik):
    """Funkcja pomocnicza do określania jednostki osi Y na podstawie nazwy wskaźnika"""
    if "(%)" in wskaznik:
        return "Wartość w procentach (%)"
    elif "dni" in wskaznik.lower() or "[Dni]" in wskaznik:
        return "Liczba dni"
    elif "(x)" in wskaznik or "Wskaźnik" in wskaznik:
        return "Mnożnik (razy)"
    elif "Przychody" in wskaznik or "Zysk" in wskaznik or "Przepływy" in wskaznik:
        return "Wartość (w walucie raportu)"
    elif "Altman" in wskaznik:
        return "Wynik Z-Score"
    else:
        return "Wartość"

def render_metric_info(wskaznik_nazwa):
    """Generuje interaktywny tooltip z opisem wskaźnika pod wykresem."""
    if wskaznik_nazwa in METRICS_INFO:
        info = METRICS_INFO[wskaznik_nazwa]
        with st.expander(f"ℹ️ Jak czytać: {wskaznik_nazwa}?"):
            st.markdown(f"**Czym to jest (Wzór):** {info['wzor']}")
            st.markdown(f"**Jak oceniać (Przedziały):** {info['przedzialy']}")
            st.markdown(f"**Po co to liczymy (Cel):** {info['cel']}")

def render_category_charts(engine_instance, lata_lista, spolka1, spolka2, kategoria_nazwa, wskazniki_kategorii):
    wybrane = st.multiselect(
        f"Wybierz wskaźniki dla analizy: {kategoria_nazwa.lower()}", 
        wskazniki_kategorii, 
        default=wskazniki_kategorii,
        key=f"ms_{kategoria_nazwa}"
    )
    
    if wybrane:
        plt.style.use('ggplot')
        cols = st.columns(2)
        
        for idx, wskaznik in enumerate(wybrane):
            val_spolka1, val_spolka2, val_sec = [], [], []
            
            for rok in lata_lista:
                c, l, s = engine_instance.get_comparison_data(spolka1, spolka2, wskaznik, rok)
                val_spolka1.append(float(c) if c != "Brak" else None)
                val_spolka2.append(float(l) if l != "Brak" else None)
                val_sec.append(float(s) if s != "Brak" else None)
            
            fig, ax = plt.subplots(figsize=(6, 4), dpi=100)
            fig.patch.set_facecolor('#FFFFFF')
            ax.set_facecolor('#FFFFFF')
            
            ax.plot(lata_lista, val_spolka1, marker='o', label=spolka1, color='#2563EB', linewidth=2.5)
            ax.plot(lata_lista, val_spolka2, marker='s', label=spolka2, color='#EF4444', linewidth=2.5)
            ax.plot(lata_lista, val_sec, marker='^', label='Średnia Sektora', color='#10B981', linestyle='--', linewidth=2)
            
            ylabel_text = get_y_axis_label(wskaznik)
            ax.set_ylabel(ylabel_text, fontsize=9, color='#4B5563', fontweight='bold')
            
            for i, x_val in enumerate(lata_lista):
                if val_spolka1[i] is not None:
                    ax.text(x_val, val_spolka1[i], f'{val_spolka1[i]:.2f}', color='#2563EB', fontsize=8, ha='center', va='bottom', fontweight='bold')
                if val_spolka2[i] is not None:
                    ax.text(x_val, val_spolka2[i], f'{val_spolka2[i]:.2f}', color='#EF4444', fontsize=8, ha='center', va='top', fontweight='bold')
                if val_sec[i] is not None:
                    ax.text(x_val, val_sec[i], f'{val_sec[i]:.2f}', color='#10B981', fontsize=8, ha='left', va='center', alpha=0.8)

            ax.set_title(wskaznik, fontsize=11, fontweight='bold', pad=15, color='#374151')
            ax.set_xticks(lata_lista)
            
            y_min, y_max = ax.get_ylim()
            ax.set_ylim(y_min - (y_max - y_min) * 0.05, y_max + (y_max - y_min) * 0.1)

            for spine in ax.spines.values():
                spine.set_color('#E5E7EB')
                
            ax.grid(True, linestyle='solid', color='#F3F4F6', alpha=0.7)
            ax.legend(loc='best', fontsize=9, frameon=False)
            fig.tight_layout()
            
            # Wrzucenie wykresu i wiedzy edukacyjnej do odpowiedniej kolumny
            with cols[idx % 2]:
                st.pyplot(fig)
                render_metric_info(wskaznik)


def create_cf_chart(engine_instance, lata_lista, spolka_nazwa):
    cf_op, cf_inv, cf_fin = [], [], []
    for rok in lata_lista:
        op, _, _ = engine_instance.get_comparison_data(spolka_nazwa, spolka_nazwa, 'Przepływy środków pieniężnych z działalności operacyjnej', rok)
        inv, _, _ = engine_instance.get_comparison_data(spolka_nazwa, spolka_nazwa, 'Przepływy środków pieniężnych z działalności inwestycyjnej', rok)
        fin, _, _ = engine_instance.get_comparison_data(spolka_nazwa, spolka_nazwa, 'Przepływy środków pieniężnych z działalności finansowej', rok)

        cf_op.append(float(op) if op != "Brak" else 0)
        cf_inv.append(float(inv) if inv != "Brak" else 0)
        cf_fin.append(float(fin) if fin != "Brak" else 0)

    fig, ax = plt.subplots(figsize=(6, 4), dpi=100)
    fig.patch.set_facecolor('#FFFFFF')
    ax.set_facecolor('#FFFFFF')
    
    x = np.arange(len(lata_lista))
    width = 0.25

    bars1 = ax.bar(x - width, cf_op, width, label='Operacyjne (OCF)', color='#10B981')
    bars2 = ax.bar(x, cf_inv, width, label='Inwestycyjne (ICF)', color='#F59E0B')
    bars3 = ax.bar(x + width, cf_fin, width, label='Finansowe (FCF)', color='#EF4444')

    ax.axhline(0, color='black', linewidth=1)
    ax.set_title(f"Struktura Cash Flow: {spolka_nazwa}", fontsize=11, fontweight='bold', pad=10, color='#374151')
    ax.set_xticks(x)
    ax.set_xticklabels(lata_lista)
    
    ax.set_ylabel("Wartość (w walucie raportu)", fontsize=9, color='#4B5563', fontweight='bold')
    
    for spine in ax.spines.values():
        spine.set_color('#E5E7EB')
        
    ax.grid(True, linestyle='solid', color='#F3F4F6', alpha=0.7, axis='y')
    ax.legend(loc='upper center', bbox_to_anchor=(0.5, -0.15), ncol=3, fontsize=9, frameon=False)
    fig.tight_layout()
    return fig


def render_dupont_tab(engine_instance, lata_lista, spolka1, spolka2):
    st.markdown("### Dynamiczna Analiza Du Ponta w Czasie")
    st.markdown("**Model Du Ponta:** ROE = Rentowność Sprzedaży (ROS) x Rotacja Aktywów x Mnożnik Kapitału")
    
    skladniki_duponta = [
        'Rentowność kapitału własnego (ROE) (%)',
        'Rentowność sprzedaży (ROS) (%)', 
        'Wskaźnik rotacji aktywów (x)', 
        'Mnożnik kapitału własnego (x)'
    ]
    
    wybrany_wskaznik = st.selectbox(
        "Wybierz element analizy Du Ponta do wyświetlenia:", 
        skladniki_duponta, 
        index=0
    )
    
    plt.style.use('ggplot')
    val_spolka1, val_spolka2, val_sec = [], [], []
    
    for rok in lata_lista:
        c, l, s = engine_instance.get_comparison_data(spolka1, spolka2, wybrany_wskaznik, rok)
        val_spolka1.append(float(c) if c != "Brak" else None)
        val_spolka2.append(float(l) if l != "Brak" else None)
        val_sec.append(float(s) if s != "Brak" else None)
        
    fig, ax = plt.subplots(figsize=(10, 5), dpi=100)
    fig.patch.set_facecolor('#FFFFFF')
    ax.set_facecolor('#FFFFFF')
    
    ax.plot(lata_lista, val_spolka1, marker='o', label=spolka1, color='#2563EB', linewidth=2.5)
    ax.plot(lata_lista, val_spolka2, marker='s', label=spolka2, color='#EF4444', linewidth=2.5)
    ax.plot(lata_lista, val_sec, marker='^', label='Średnia Sektora', color='#10B981', linestyle='--', linewidth=2)
    
    ax.set_ylabel(get_y_axis_label(wybrany_wskaznik), fontsize=9, color='#4B5563', fontweight='bold')
    
    for i, x_val in enumerate(lata_lista):
        if val_spolka1[i] is not None:
            ax.text(x_val, val_spolka1[i], f'{val_spolka1[i]:.2f}', color='#2563EB', fontsize=8, ha='center', va='bottom', fontweight='bold')
        if val_spolka2[i] is not None:
            ax.text(x_val, val_spolka2[i], f'{val_spolka2[i]:.2f}', color='#EF4444', fontsize=8, ha='center', va='top', fontweight='bold')
            
    ax.set_title(wybrany_wskaznik, fontsize=12, fontweight='bold', pad=15, color='#374151')
    ax.set_xticks(lata_lista)
    
    y_min, y_max = ax.get_ylim()
    ax.set_ylim(y_min - (y_max - y_min) * 0.05, y_max + (y_max - y_min) * 0.1)
    
    for spine in ax.spines.values():
        spine.set_color('#E5E7EB')
        
    ax.grid(True, linestyle='solid', color='#F3F4F6', alpha=0.7)
    ax.legend(loc='best', fontsize=10, frameon=False)
    
    fig.tight_layout()
    st.pyplot(fig)
    render_metric_info(wybrany_wskaznik)


def render_altman_tab(engine_instance, lata_lista, spolka1, spolka2):
    st.markdown("### Ocena Bankructwa w Czasie (Altman Z-Score)")
    
    plt.style.use('ggplot')
    val_spolka1, val_spolka2, val_sec = [], [], []
    
    for rok in lata_lista:
        c, l, s = engine_instance.get_comparison_data(spolka1, spolka2, 'Z-Score (Altman)', rok)
        val_spolka1.append(float(c) if c != "Brak" else None)
        val_spolka2.append(float(l) if l != "Brak" else None)
        val_sec.append(float(s) if s != "Brak" else None)
        
    fig, ax = plt.subplots(figsize=(10, 5), dpi=100)
    fig.patch.set_facecolor('#FFFFFF')
    ax.set_facecolor('#FFFFFF')
    
    ax.plot(lata_lista, val_spolka1, marker='o', label=spolka1, color='#2563EB', linewidth=2.5)
    ax.plot(lata_lista, val_spolka2, marker='s', label=spolka2, color='#EF4444', linewidth=2.5)
    ax.plot(lata_lista, val_sec, marker='^', label='Średnia Sektora', color='#10B981', linestyle='--', linewidth=2)
    
    ax.set_ylabel("Wynik Z-Score", fontsize=9, color='#4B5563', fontweight='bold')
    
    for i, x_val in enumerate(lata_lista):
        if val_spolka1[i] is not None:
            ax.text(x_val, val_spolka1[i], f'{val_spolka1[i]:.2f}', color='#2563EB', fontsize=8, ha='center', va='bottom', fontweight='bold')
        if val_spolka2[i] is not None:
            ax.text(x_val, val_spolka2[i], f'{val_spolka2[i]:.2f}', color='#EF4444', fontsize=8, ha='center', va='top', fontweight='bold')
            
    ax.axhline(y=2.6, color='#155724', linestyle=':', linewidth=2, label='Strefa Bezpieczna (> 2.6)')
    ax.axhline(y=1.1, color='#721c24', linestyle=':', linewidth=2, label='Zagrożenie Bankructwem (< 1.1)')
    
    ax.set_title('Z-Score (Altman) na przestrzeni lat', fontsize=12, fontweight='bold', pad=15, color='#374151')
    ax.set_xticks(lata_lista)
    
    y_min, y_max = ax.get_ylim()
    ax.set_ylim(y_min - (y_max - y_min) * 0.05, y_max + (y_max - y_min) * 0.1)
    
    for spine in ax.spines.values():
        spine.set_color('#E5E7EB')
        
    ax.grid(True, linestyle='solid', color='#F3F4F6', alpha=0.7)
    
    ax.legend(loc='upper center', bbox_to_anchor=(0.5, -0.15), ncol=3, fontsize=10, frameon=False)
    
    fig.tight_layout()
    st.pyplot(fig)
    render_metric_info('Z-Score (Altman)')

    st.markdown("---")
    st.markdown("#### Ranking Altmana dla wybranego roku")
    wybrany_rok = st.selectbox("Wybierz rok do rankingu:", lata_lista, index=len(lata_lista)-1, key="altman_rok_ranking")

    ranking_df = engine_instance.get_altman_ranking(wybrany_rok)

    if ranking_df.empty:
        st.warning("Brak danych do wyliczenia modelu Altmana.")
        return

    ranking_df['Diagnoza / Status'] = ranking_df['Wartosc'].apply(
        lambda z: "Strefa bezpieczna" if z > 2.6 else ("Strefa szara (Uwaga)" if z >= 1.1 else "Zagrożenie bankructwem!")
    )
    ranking_df.columns = ["Firma", "Wynik Z-Score", "Diagnoza / Status"]

    def highlight_status(s):
        if s['Diagnoza / Status'] == 'Strefa bezpieczna':
            return ['background-color: #d4edda; color: #155724'] * len(s)
        elif s['Diagnoza / Status'] == 'Strefa szara (Uwaga)':
            return ['background-color: #fff3cd; color: #856404'] * len(s)
        else:
            return ['background-color: #f8d7da; color: #721c24'] * len(s)

    st.dataframe(ranking_df.style.apply(highlight_status, axis=1), use_container_width=True)


# ==========================================
# 3. WEBOWY INTERFEJS STREAMLIT (GŁÓWNY FLOW)
# ==========================================
engine = AdvancedFinancialEngine()

st.sidebar.markdown("### 1. Wgraj Baze Danych")
uploaded_files = st.sidebar.file_uploader("Dodaj pliki CSV z danymi spółek", accept_multiple_files=True, type=['csv'])

if not uploaded_files:
    st.info("Oczekuję na dane. Użyj panelu bocznego, aby wgrać pliki CSV.")
    st.stop()

zaladowano = False
with st.spinner('Przetwarzanie wgranych plików...'):
    for plik in uploaded_files:
        if engine.load_emis_file_from_upload(plik):
            zaladowano = True

if not zaladowano:
    st.error("Błąd parsowania. Upewnij się, że wgrałeś prawidłowe raporty finansowe.")
    st.stop()

engine.calculate_indicators()

dostepne_firmy = sorted(engine.kpi_data['Firma'].unique().tolist())
if len(dostepne_firmy) < 2:
    st.warning("Wgraj raporty przynajmniej dwóch różnych firm, aby aktywować porównania.")
    st.stop()

st.sidebar.markdown("### 2. Konfiguracja Analizy")
spolka1 = st.sidebar.selectbox("Spółka 1 (Główna)", dostepne_firmy, index=0)
indeks_spolki2 = 1 if len(dostepne_firmy) > 1 else 0
spolka2 = st.sidebar.selectbox("Spółka 2 (Porównawcza)", dostepne_firmy, index=indeks_spolki2)

st.markdown("<h1 style='text-align: center; color: #1E3A8A;'>📈 Dashboard Finansowy PRO</h1>", unsafe_allow_html=True)
st.markdown(f"<h4 style='text-align: center; color: #6B7280; margin-bottom: 2rem;'>Analiza Spółek: {spolka1} vs {spolka2} na tle Całego Sektora</h4>", unsafe_allow_html=True)

wskazniki_lista = [
    'Przychody ogółem', 'Zysk z działalności operacyjnej',
    'Dynamika przychodów r/r (%)',
    'Wskaźnik bieżącej płynności (WBP)', 'Wskaźnik szybkiej płynności (WSP)', 
    'Wskaźnik natychmiastowej płynności (WNP)', 'Cykl obrotu zapasami w dniach (COZ)', 
    'Cykl konwersji gotówki (CKG) [Dni]', 'Wskaźnik wydajności gotówkowej sprzedaży (WWGS)',
    'Marża brutto na sprzedaży (%)', 'Rentowność sprzedaży (ROS) (%)', 
    'Rentowność aktywów (ROA) (%)', 'Rentowność kapitału własnego (ROE) (%)', 
    'Marża operacyjna (EBIT) (%)', 'Marża EBITDA (%)', 'ROCE (Kapitał zaangażowany) (%)',
    'Wskaźnik samofinansowania', 'Wskaźnik ogólnego zadłużenia', 'Struktura aktywów (SA)', 
    'Wskaźnik pokrycia zapasów kapitałem prac. (WPZKP)', 'Udział zapasów w aktywach obrotowych (%)',
    'Złota Reguła Bilansowa (x)', 
    'Przepływy środków pieniężnych z działalności operacyjnej',
    'Przepływy środków pieniężnych z działalności inwestycyjnej',
    'Przepływy środków pieniężnych z działalności finansowej'
]

lata = [2021, 2022, 2023, 2024, 2025]

wskazniki_skala = [
    'Przychody ogółem', 'Zysk z działalności operacyjnej'
]

wskazniki_plynnosc = [
    'Wskaźnik bieżącej płynności (WBP)', 'Wskaźnik szybkiej płynności (WSP)', 
    'Wskaźnik natychmiastowej płynności (WNP)', 'Cykl konwersji gotówki (CKG) [Dni]', 
    'Wskaźnik wydajności gotówkowej sprzedaży (WWGS)'
]

wskazniki_rentownosc = [
    'Marża brutto na sprzedaży (%)', 'Marża operacyjna (EBIT) (%)', 'Marża EBITDA (%)',
    'Rentowność sprzedaży (ROS) (%)', 'Rentowność aktywów (ROA) (%)', 
    'Rentowność kapitału własnego (ROE) (%)', 'ROCE (Kapitał zaangażowany) (%)'
]

wskazniki_majatkowa = [
    'Wskaźnik ogólnego zadłużenia', 'Wskaźnik samofinansowania', 
    'Struktura aktywów (SA)', 'Udział zapasów w aktywach obrotowych (%)', 
    'Wskaźnik pokrycia zapasów kapitałem prac. (WPZKP)',
    'Złota Reguła Bilansowa (x)'
]

wskazniki_rynkowa = [
    'Dynamika przychodów r/r (%)', 'Cykl obrotu zapasami w dniach (COZ)'
]

tab1, tab2, tab3, tab4 = st.tabs([
    "📊 Analiza Trendów", 
    "📋 Baza Danych", 
    "🧩 Analiza Du Ponta", 
    "🚨 Ocena Bankructwa"
])

with tab1:
    st.markdown("### Wykresy: Grupy Analityczne")
    
    subtab_skala, subtab_plynnosc, subtab_rentownosc, subtab_majatkowa, subtab_rynkowa = st.tabs([
        "📊 Skala",
        "💧 Płynność", 
        "💰 Rentowność", 
        "🏢 Majątkowa-Kapitałowa", 
        "🛒 Pozycja Rynkowa"
    ])

    with subtab_skala:
        render_category_charts(engine, lata, spolka1, spolka2, "Skali", wskazniki_skala)
    
    with subtab_plynnosc:
        render_category_charts(engine, lata, spolka1, spolka2, "Płynności", wskazniki_plynnosc)
        
        st.markdown("---")
        st.markdown("### Struktura Przepływów Pieniężnych (Cash Flow)")
        
        col_cf1, col_cf2 = st.columns(2)
        with col_cf1:
            st.pyplot(create_cf_chart(engine, lata, spolka1))
            with st.expander("ℹ️ Jak czytać struktury przepływów (Cash Flow)?"):
                st.markdown("**Czym to jest:** Układ trzech przepływów pokazujący skąd firma ma gotówkę, w co ją pompuje i jak reguluje długi.")
                st.markdown("**Najlepszy układ (tzw. dojrzały, bezpieczny): [+ Operacyjne, - Inwestycyjne, - Finansowe].** Oznacza to, że firma zarabia na swojej działalności (operacyjny > 0), a nadwyżki wykorzystuje na rozwój sprzętu/budynków (inwestycyjny < 0) oraz spłatę banków lub dywidend (finansowy < 0).")
                st.markdown("**Gorsze układy:** Np. ujemny operacyjny połączony z dodatnim finansowym (firma przepala gotówkę z biznesu i ratuje się zaciąganiem nowych kredytów).")

        with col_cf2:
            if spolka1 != spolka2:
                st.pyplot(create_cf_chart(engine, lata, spolka2))
                with st.expander("ℹ️ Jak czytać struktury przepływów (Cash Flow)?"):
                    st.markdown("**Czym to jest:** Układ trzech przepływów pokazujący skąd firma ma gotówkę, w co ją pompuje i jak reguluje długi.")
                    st.markdown("**Najlepszy układ (tzw. dojrzały, bezpieczny): [+ Operacyjne, - Inwestycyjne, - Finansowe].** Oznacza to, że firma zarabia na swojej działalności (operacyjny > 0), a nadwyżki wykorzystuje na rozwój sprzętu/budynków (inwestycyjny < 0) oraz spłatę banków lub dywidend (finansowy < 0).")
                    st.markdown("**Gorsze układy:** Np. ujemny operacyjny połączony z dodatnim finansowym (firma przepala gotówkę z biznesu i ratuje się zaciąganiem nowych kredytów).")

        
    with subtab_rentownosc:
        render_category_charts(engine, lata, spolka1, spolka2, "Rentowności", wskazniki_rentownosc)
        
    with subtab_majatkowa:
        render_category_charts(engine, lata, spolka1, spolka2, "Majątkowo-Kapitałowa", wskazniki_majatkowa)
        
    with subtab_rynkowa:
        render_category_charts(engine, lata, spolka1, spolka2, "Pozycji Rynkowej", wskazniki_rynkowa)

with tab2:
    st.markdown("### Pełne zestawienie analityczne")
    
    tabela_danych = []
    for rok in lata:
        for w in wskazniki_lista:
            val_s1, val_s2, sek = engine.get_comparison_data(spolka1, spolka2, w, rok)
            tabela_danych.append({
                "Rok": rok,
                "Wskaźnik Finansowy": w,
                spolka1: val_s1,
                spolka2: val_s2,
                "Średnia Sektora": sek
            })
    
    df_tabela = pd.DataFrame(tabela_danych)
    st.dataframe(df_tabela, use_container_width=True, height=600)

with tab3:
    render_dupont_tab(engine, lata, spolka1, spolka2)

with tab4:
    render_altman_tab(engine, lata, spolka1, spolka2)
