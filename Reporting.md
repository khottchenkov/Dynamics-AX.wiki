# Override Sales invoice report
## Summary

A typical task in D365 is to override the design of the Sales invoice report.
This is possible with only one way - to make a duplicated SSRS report and override standard report to run a new report.
The new report can be registered in the Print management as a new design so that User can select which one to use.

Also there is sometimes a need to run different reports based on some identified on the Invoice record. With this need, there is no solution for the pure setup as system can handle only 1 active report design per 1 type. So some coding is required.

## Solution

The solution is to create a brand new Print management type and assign the new report to that type, plus add logic that will change identify the report type on the fly.
* see [How to add new Report type to Print management setup](https://robscode.onl/d365-how-to-add-a-custom-form-letter-report-type/)
* see [Add new custom report in Print Management in D365 FO - Dynamics 365 Finance Forum Community Forum](https://community.dynamics.com/365/financeandoperations/f/dynamics-365-for-finance-and-operations-forum/366787/add-new-custom-report-in-print-management-in-d365-fo)

Once this is done, the next step is to switch the Sales invoice controller to the other type on the fly. For that there are also several options.

### Create a new menu items and refer those to a new child controller class.

    public final class ANASalesInvoiceController extends SalesInvoiceController
    {
        public static ANASalesInvoiceController construct()
        {
            ANASalesInvoiceController controller = new ANASalesInvoiceController();
            return controller;
        }

        public static void main(Args _args)
        {
            ANASalesInvoiceController formLetterController = ANASalesInvoiceController::construct();
            formLetterController.parmArgs(_args);
            formLetterController.parmReportName(PrintMgmtDocType::construct(formLetterController.printMgmtDocumentType()).getDefaultReportFormat());
            formLetterController.parmShowDialog(false);
            formLetterController.startOperation();
        }
    }

### Use existing menu items and extend the existing SalesInvoiceController

    [ExtensionOf(classStr(SalesInvoiceController))]
    final class ANASalesInvoiceControllerClass_Extension
    {
        protected void initFormLetterReport()
        {
            if (this.printMgmtDocumentType() == PrintMgmtDocumentType::ANARentalOrderInvoice)
            {
                // releasing objects initiated in main
                reportRun       = null;
                reportContract  = null;

                this.parmReportName(PrintMgmtDocType::construct(this.printMgmtDocumentType()).getDefaultReportFormat());
                this.getReportContract();
            }

            next initFormLetterReport();
        }

        public PrintMgmtDocumentType printMgmtDocumentType()
        {
            PrintMgmtDocumentType   ret;
        
            ret = next printMgmtDocumentType();

            if (this.anaIsCustomInvoice())
            {
                ret = PrintMgmtDocumentType::<New_Custom_Type>;
            }

            return ret;
        }

        private boolean anaIsCustomInvoice()
        {
            // Case when running from the Form
            if (this.parmArgs() &&
                this.parmArgs().record() &&
                this.parmArgs().dataset() == tableNum(CustInvoiceJour))
            {
                CustInvoiceJour     custInvoiceJourLocal = this.parmArgs().record() as CustInvoiceJour;

                if (<Custom_Case>)
                {
                    return true;
                }
            }

            // Case when running from posting
            if (classIdGet(this.parmArgs().caller()) == classNum(SalesInvoiceJournalPrint))
            {
                SalesInvoiceJournalPrint salesInvoiceJournalPrintLocal = this.parmArgs().caller();
                SalesTable               salesTableLocal = salesInvoiceJournalPrintLocal.parmSalesTable();

                if (<Custom_Case>)
                {
                    return true;
                }
            }
        }
    }