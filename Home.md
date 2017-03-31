using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace subscriptionExceptionTest
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        double[] value = { 40, 14, 28, 23, 84, 75, 65, 79, 87, 59, 1000, 71, 142, 123, 154, 135, 146, 157, 128, 199 };

        private void Form1_Load(object sender, EventArgs e)
        {

        }

        private void label2_Click(object sender, EventArgs e)
        {

        }

        private void button1_Click(object sender, EventArgs e)
        {
            try
            {
                label2.Text = value[int.Parse(textBox1.Text)].ToString();
                label2.Visible = true;
            }

            catch (IndexOutOfRangeException a)
            {
                label3.Text = a.Message;
                label3.Visible = true;
                label2.Visible = false;
            }
        }

        private void label3_Click(object sender, EventArgs e)
        {

        }
    }
}
