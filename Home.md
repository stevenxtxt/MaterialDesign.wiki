Welcome to the MaterialDesign wiki!
final Intent sendIntent = new Intent();
            sendIntent.setAction(Intent.ACTION_SEND);
            sendIntent.putExtra(Intent.EXTRA_TEXT, getShareText());

            if (recipe != null && recipe.getContent() != null) {
                sendIntent.putExtra(Intent.EXTRA_SUBJECT, recipe.getContent().getTitle());
            }

            sendIntent.setType("text/plain");
            getContext().startActivity(Intent
                .createChooser(sendIntent, getResources().getText(R.string.button_share_title)));