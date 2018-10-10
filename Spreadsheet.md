The spreadsheet interface within this gem is a stripped-down version of the excellent google_drive gem, only exposing those methods we need to write tables.

initialise(spreadsheet_title) - opens the spreadsheet with that name. Opens on the first sheet on the first empty row.

new_sheet(sheet_name String) - Creates a new sheet in the connected spreadsheet with the given name. If such a spreadsheet already exists, it is deleted & a blank one created in its place.

insert_new_row(row_detail Array) - Adds a row to the most recently-created sheet, in the first column that is empty. Each element of the array is put into its own cell.

insert_new_rows([row_detail Array] Array) - same as insert_new_row, but expects an array of arrays to add multiple rows at the same time.

save - required to commit the changes you've made. This is a lengthy cal, so for speed, it is best to only do this once you've finished writing everything you want to write to the current sheet.

all_rows - returns all rows from the current sheet.