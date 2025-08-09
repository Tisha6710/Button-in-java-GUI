# Button-in-java-GUI
package Swing;

import javax.swing.*;
import java.awt.event.*;

public class MyFramee extends JFrame implements ActionListener {
    JButton button;

    MyFramee() {
        button = new JButton();
        button.setBounds(120, 100, 100, 50);
        button.addActionListener(this);

        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        this.setSize(500, 500);
        this.setLayout(null);
        this.setVisible(true);
        this.add(button);
    }

    public void actionPerformed(ActionEvent e) {
        if (e.getSource() == button) {
            System.out.println("pool");
        }
    }

    public static void main(String[] args) {
        new MyFramee();
    }
}
