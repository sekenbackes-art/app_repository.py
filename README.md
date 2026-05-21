from kivymd.app import MDApp
from kivymd.uix.screen import MDScreen
from kivymd.uix.boxlayout import MDBoxLayout
from kivymd.uix.button import MDRaisedButton, MDFlatButton
from kivymd.uix.textfield import MDTextField
from kivymd.uix.label import MDLabel
from kivymd.uix.menu import MDDropdownMenu
from kivymd.uix.dialog import MDDialog
from kivy.metrics import dp

class ApplicationTransfert(MDApp):
    def build(self):
        self.theme_cls.primary_palette = "Blue"
        self.theme_cls.theme_style = "Light"
        
        # --- BASE DE DONNÉES SIMULÉE ---
        self.utilisateurs = {
            "0707070707": {"nom": "Amadou", "reseau": "Orange Money", "solde": 50000.0},
            "0505050505": {"nom": "Clara", "reseau": "Moov Money", "solde": 20000.0},
            "0101010101": {"nom": "Koffi", "reseau": "MTN Mobile Money", "solde": 10000.0},
            "0202020202": {"nom": "Fatou", "reseau": "Wave", "solde": 5000.0},
            "0909090909": {"nom": "Concepteur (Moi)", "reseau": "Wave", "solde": 0.0} # Compte de retrait
        }
        self.cagnotte_plateforme = 0.0
        self.numero_concepteur = "0909090909"

        # --- INTERFACE GRAPHIQUE (UI) ---
        screen = MDScreen()
        layout = MDBoxLayout(orientation='vertical', padding=dp(20), spacing=dp(15))

        # Titre de l'application
        layout.add_widget(MDLabel(
            text="AfriqXfer - Inter-Réseau", 
            font_style="H4", 
            halign="center",
            size_hint_y=None, 
            height=dp(50)
        ))

        # Formulaire de transfert
        self.input_exp = MDTextField(hint_text="Numéro Expéditeur", phone=True)
        self.input_dest = MDTextField(hint_text="Numéro Destinataire", phone=True)
        self.input_montant = MDTextField(hint_text="Montant (XOF)", input_filter="int")
        
        layout.add_widget(self.input_exp)
        layout.add_widget(self.input_dest)
        layout.add_widget(self.input_montant)

        # Bouton d'action de transfert
        btn_transfert = MDRaisedButton(
            text="Effectuer le Transfert (Frais 1%)", 
            pos_hint={"center_x": 0.5},
            size_hint_x=0.9,
            on_release=self.traiter_transfert
        )
        layout.add_widget(btn_transfert)

        # --- ZONE CONCEPTEUR (ADMIN) ---
        layout.add_widget(MDLabel(text="Espace Administrateur / Concepteur", font_style="Subtitle1", halign="center"))
        
        self.label_cagnotte = MDLabel(
            text=f"Commissions vus : {self.cagnotte_plateforme} XOF", 
            halign="center",
            theme_text_color="Secondary"
        )
        layout.add_widget(self.label_cagnotte)

        self.label_solde_concepteur = MDLabel(
            text=f"Mon Solde Wave Perso : {self.utilisateurs[self.numero_concepteur]['solde']} XOF", 
            halign="center"
        )
        layout.add_widget(self.label_solde_concepteur)

        btn_retrait = MDFlatButton(
            text="Retirer mes gains vers mon Wave", 
            pos_hint={"center_x": 0.5},
            theme_text_color="Custom",
            text_color="green",
            on_release=self.retirer_gains
        )
        layout.add_widget(btn_retrait)

        screen.add_widget(layout)
        return screen

    # --- LOGIQUE MÉTIER ---
    def traiter_transfert(self, instance):
        exp = self.input_exp.text.strip()
        dest = self.input_dest.text.strip()
        montant_str = self.input_montant.text.strip()

        if not exp or not dest or not montant_str:
            self.afficher_dialogue("Erreur", "Veuillez remplir tous les champs.")
            return

        if exp not in self.utilisateurs or dest not in self.utilisateurs:
            self.afficher_dialogue("Erreur", "Numéro expéditeur ou destinataire inconnu.")
            return

        montant = float(montant_str)
        compte_exp = self.utilisateurs[exp]
        compte_dest = self.utilisateurs[dest]

        # Calcul de la commission de 1% si inter-réseau
        est_inter_reseau = compte_exp["reseau"] != compte_dest["reseau"]
        frais = montant * 0.01 if est_inter_reseau else 0.0
        total_requis = montant + frais

        if compte_exp["solde"] < total_requis:
            self.afficher_dialogue("Échec", f"Solde insuffisant.\nRequis: {total_requis} XOF\nDisponible: {compte_exp['solde']} XOF")
            return

        # Exécution du transfert virtuel
        compte_exp["solde"] -= total_requis
        compte_dest["solde"] += montant
        self.cagnotte_plateforme += frais

        # Mise à jour des textes à l'écran
        self.label_cagnotte.text = f"Commissions nues : {self.cagnotte_plateforme} XOF"
        
        message_succes = (
            f"Transfert réussi !\n\n"
            f"De : {compte_exp['nom']} ({compte_exp['reseau']})\n"
            f"Vers : {compte_dest['nom']} ({compte_dest['reseau']})\n"
            f"Montant : {montant} XOF\n"
            f"Frais prélevés (1%) : {frais} XOF"
        )
        self.afficher_dialogue("Succès", message_succes)
        self.nettoyer_champs()

    def retirer_gains(self, instance):
        if self.cagnotte_plateforme <= 0:
            self.afficher_dialogue("Retrait", "Aucun gain à retirer pour le moment.")
            return

        montant_retire = self.cagnotte_plateforme
        self.cagnotte_plateforme = 0.0
        self.utilisateurs[self.numero_concepteur]["solde"] += montant_retire

        # Rafraîchissement de l'affichage
        self.label_cagnotte.text = f"Commissions nues : {self.cagnotte_plateforme} XOF"
        self.label_solde_concepteur.text = f"Mon Solde Wave Perso : {self.utilisateurs[self.numero_concepteur]['solde']} XOF"

        self.afficher_dialogue("Retrait Réussi", f"{montant_retire} XOF ont été envoyés sur votre Wave ({self.numero_concepteur}).")

    def afficher_dialogue(self, titre, texte):
        dialogue = MDDialog(
            title=titre,
            text=texte,
            buttons=[MDFlatButton(text="OK", on_release=lambda x: dialogue.dismiss())]
        )
        dialogue.open()

    def nettoyer_champs(self):
        self.input_exp.text = ""
        self.input_dest.text = ""
        self.input_montant.text = ""

if __name__ == "__main__":
    ApplicationTransfert().run()
